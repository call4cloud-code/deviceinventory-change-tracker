# Microsoft Device Inventory Agent release notes

`26.10.17.2000` → `26.11.2.1`

## Summary

The previous agent could read a Software Compliance policy and group the detection rules. `26.11.2.1` can now check those rules against installed apps, save a snapshot and send the result.

The MSI also adds a small executable called `InventoryServiceUriLauncher.exe`. Its job is to request a Software Compliance check. Device Query takes a separate route through a new pipe in `InventoryService`.

## What changed

### Facts

| MSI ProductVersion | Blob created UTC | MSI bytes | ProductCode |
| --- | --- | --- | --- |
| [26.10.17.2000](https://extensibilityagent.manage.microsoft.com/extensibilityagent/oemagentmsi/26.10.17.2000/InventoryAdaptorPackaging.msi) | 2026-10-27 | 6,082,560 | `{641413F9-DF0C-43CA-BECB-19223B47DE9C}` |
| [26.11.2.1](https://extensibilityagent.manage.microsoft.com/extensibilityagent/oemagentmsi/26.11.2.1/InventoryAdaptorPackaging.msi) | 2026-10-31 | 6,057,984 | `{891657D1-3430-4484-921E-588021404F58}` |

Both packages use UpgradeCode `{A9F6E821-BCD5-4E18-9A42-C3F8D7A9B0F2}`. The dates come from the package metadata. Tenant rollout dates are unknown.

| Comparison | Modified | Added | Removed |
| --- | --- | --- | --- |
| Payload files by SHA256 | 70 | 12 | 2 |
| Agent methods with IL bodies | 96 | 889 | 136 |
| All managed methods including dependencies | 238 | 5,778 | 136 |

The file count changes from 98 to 108. Of those, 26 match byte for byte. All five installer sequence tables match. Six custom actions contain the new version number. After replacing the version in those actions, all 32 rows match.

### Main code/data change

#### From a URI to a collection request

The installer registers the `intuneharvester` protocol. The launcher checks the URI against `InventoryServiceActivationContract`. The recognized host is `checkstatussoftwarecompliance`. For a matching request, the launcher sends service command `240` to `InventoryService`.

In `26.10.17.2000`, `OnCustomCommand` contained a single return instruction. It now checks the command, applies a limit and either queues the request or saves a pending flag until the agent starts. The shipped settings allow 10 commands in a rolling five minute window.

`QueueSoftwareComplianceCollection` builds a Collect Now request for category `Compliance` and entity set `SoftwareCompliance`. Its correlation ID starts with `company-portal-software-compliance-`.

#### From a policy to an upload

`ProcessSignedPolicies` checks `SoftwareComplianceEvaluationFlight`. With an active definition, the coordinator uses Application Inventory for the current run. `TryMatch` checks MSI product codes and package full names. The report includes a software ID, name, state and error information.

If the device has no Application Inventory policy, the coordinator creates an empty application snapshot with the error `No Application Inventory policy found`. It still calls `EvaluateAndPersist`. An empty app list can also carry an error. That distinction matters when you are trying to work out whether an app is missing or the agent could not check for it.

`EvaluateAndPersist` compares the application results with the latest stored snapshot. Equivalent results can keep the existing snapshot ID. The uploader checks that ID against `LastSoftwareComplianceUploadedSnapshotId`. A separate feature, `SoftwareComplianceAlwaysUploadSnapshotFlight`, allows an already uploaded snapshot to be sent again. After a successful upload, the client can save the snapshot ID in its internal uploader state.

#### Device Query

`ConfigureDeviceQueryPipeServer` checks `EnableInventoryServiceDeviceQueryPipe`. When enabled, `OnStart` can start the listener. `DeviceQueryExecutionService::Execute` checks the request, parses the query using `KustoParser`, evaluates the table and converts the result to a response.

The package includes `Microsoft.Management.Clients.IntuneManagementExtension.PivotParser.dll`, file version `1.106.105.0`. The accompanying feature documentation says the routing key is shared with SideCar. The IME caller is outside this MSI.

#### Declared Configuration refresh

The scheduler also gains `TriggerDCRefreshAndWaitForPolicies`. In the service startup path the agent receives a delay of 15,000 milliseconds. The helper waits, attempts a Declared Configuration refresh, then waits again. It searches for the scheduled task under EnterpriseMgmt and can skip the refresh if it finds no enrollment. The waits alone do not confirm policy delivery.

## Why it matters

### Facts

| Question | What the agent checks |
| --- | --- |
| Can it accept another check? | Command type, recent command count and whether the agent is running |
| Can it evaluate software? | Feature state, active definitions and Application Inventory prerequisites |
| Does it need a new snapshot? | Whether the application results match the latest stored results |
| Should it upload again? | Snapshot ID, previous upload state and the separate repeat upload feature |
| Can it answer a Device Query? | The pipe feature, request checks and support for the requested entity |

`TriggerDataUpload` contains explicit branches that skip the normal device and application inventory uploads for a collection limited to Software Compliance. The service can continue running if the Device Query listener fails to start.

### Interpretation

A repeat request can finish without a new upload. The service can accept the command, evaluate the same apps and retain the same snapshot. If it already sent that snapshot, the uploader can stop there.

When troubleshooting, follow the correlation ID to the collection first. Then compare the stored snapshot ID with the last one uploaded. For a Device Query issue, start with the listener and request result instead.

## Changed components

### MSI/package

The MSI adds four `Registry` rows under `HKLM\SOFTWARE\Classes\intuneharvester`, including the open command. It adds a `UriLauncher` folder and component, updates the service permissions entry and adds a permissions entry for the launcher folder.

The MSI adds 12 files across five areas.

| Area | Added files |
| --- | --- |
| Launcher | `InventoryServiceUriLauncher.exe`, its config and `UriLauncherActivationContract.dll` |
| Service | `Microsoft.Intune.Inventory.Service.ActivationContract.dll` |
| Query | `Microsoft.Intune.Inventory.DeviceQuery.dll`, its config and XML |
| Metadata | `Microsoft.Intune.InventoryMetadata.ResourcesProvider.dll`, its config and XML |
| Dependencies | `Microsoft.Management.Clients.IntuneManagementExtension.PivotParser.dll` and `Newtonsoft.Json.dll` |

The separate x64 and x86 runtime entries for `e_sqlite3.dll` disappear. The service still ships `e_sqlite3.dll` with file version `3.53.3.0`.

### Collection and embedded metadata

`ActionProcessorFactory` adds certificate and process collection. The new resources assembly has 2,112 manifest entries. Of those, 125 are under `Pivot.Windows` across 16 filename groups. Examples include `Certificate`, `Process`, `FileInfo`, `WindowsEvent` and `WindowsRegistry`.

The assembly also contains Windows 11 STIG V2R3, V2R5 and V2R7 resources and CIS V400 and V500 resources. These are counts and names of packaged resources. They do not measure exposed queries, policies or supported settings.

### Payload refresh

| File | 26.10.17.2000 bytes | 26.11.2.1 bytes |
| --- | --- | --- |
| `InventoryServiceUriLauncher.exe` | Absent | 16,184 |
| `Microsoft.Intune.Inventory.DeviceQuery.dll` | Absent | 73,056 |
| `Microsoft.Intune.InventoryMetadata.ResourcesProvider.dll` | Absent | 4,085,048 |
| `Microsoft.Intune.Inventory.Service.Library.dll` | 271,696 | 334,136 |
| `Microsoft.Intune.Inventory.Uploader.Client.Library.dll` | 171,384 | 181,048 |
| `Microsoft.Intune.Inventory.Uploader.SharedDB.Library.dll` | 109,432 | 116,064 |
| `Microsoft.Intune.ExtensibilityAgent.Common.dll` | 465,784 | 499,000 |
| `e_sqlite3.dll` | 1,920,360 | 1,988,944 |

## Mermaid function flow

### 1. How a Software Compliance request reaches the agent

```mermaid
flowchart TD
    A["Windows opens the registered intuneharvester handler"] --> B["InventoryServiceUriLauncher checks the URI"]
    B --> C{"Recognized compliance request?"}
    C -->|No| D["Stop without sending a command"]
    C -->|Yes| E["Send command 240 to InventoryService"]
    E --> F{"Within the command limit?"}
    F -->|No| G["Log the throttled request and stop"]
    F -->|Yes| H{"Is the agent running?"}
    H -->|No| I["Remember a pending check until startup"]
    H -->|Yes| J["QueueSoftwareComplianceCollection"]
    I --> J
    J --> K["Queue Collect Now for SoftwareCompliance"]

    classDef start fill:#16395B,stroke:#16395B,color:#FFFFFF
    classDef check fill:#FFF4D8,stroke:#BF8625,color:#513B12
    classDef action fill:#EDF5FE,stroke:#6496C8,color:#153552
    classDef result fill:#E0F5EF,stroke:#268271,color:#114D42
    classDef skip fill:#F4F5F7,stroke:#909BA8,color:#374959
    class A start
    class C,F,H check
    class B,E,I,J action
    class K result
    class D,G skip
```

### 2. Why a check can finish without a new upload

```mermaid
flowchart TD
    A["ProcessSignedPolicies"] --> B{"Evaluation enabled with active definitions?"}
    B -->|No| C["Skip this evaluation"]
    B -->|Yes| D{"Application inventory available?"}
    D -->|No| E["Record the prerequisite error"]
    D -->|Yes| F["Check the installed apps"]
    E --> N["Create the report"]
    F --> N
    N --> G{"Same results as the latest snapshot?"}
    G -->|Yes| H["Keep the existing snapshot"]
    G -->|No| I["Save a new snapshot"]
    H --> J["Uploader reads the newest snapshot"]
    I --> J
    J --> K{"Already uploaded and repeat upload disabled?"}
    K -->|Yes| L["Skip the duplicate upload"]
    K -->|No| M["Validate the payload and send if valid"]

    classDef start fill:#16395B,stroke:#16395B,color:#FFFFFF
    classDef check fill:#FFF4D8,stroke:#BF8625,color:#513B12
    classDef action fill:#EDF5FE,stroke:#6496C8,color:#153552
    classDef result fill:#E0F5EF,stroke:#268271,color:#114D42
    classDef skip fill:#F4F5F7,stroke:#909BA8,color:#374959
    class A start
    class B,D,G,K check
    class F,N,H,I,J action
    class M result
    class C,E,L skip
```

### 3. How Device Query uses InventoryService

```mermaid
flowchart TD
    A["ConfigureDeviceQueryPipeServer"] --> B{"Device Query pipe enabled?"}
    B -->|No| C["Continue without the listener"]
    B -->|Yes| D["OnStart tries to start the listener"]
    D -->|Startup failed| C
    D -->|Listening| E["Read a Device Query request"]
    E --> F{"Request valid and within deadline?"}
    F -->|No| G["Return an error"]
    F -->|Yes| H["Parse the query and resolve entity metadata"]
    H --> I["Evaluate the table with the selected provider"]
    I --> J["Convert the table into a query response"]

    classDef start fill:#16395B,stroke:#16395B,color:#FFFFFF
    classDef check fill:#FFF4D8,stroke:#BF8625,color:#513B12
    classDef action fill:#EDF5FE,stroke:#6496C8,color:#153552
    classDef result fill:#E0F5EF,stroke:#268271,color:#114D42
    classDef skip fill:#F4F5F7,stroke:#909BA8,color:#374959
    class A start
    class B,F check
    class D,E,H,I action
    class J result
    class C,G skip
```

### 4. When the scheduler requests a policy refresh

```mermaid
flowchart TD
    A["CollectionScheduler restores scan state"] --> B["Wait for the configured delay"]
    B --> C["TriggerOnceIfNeeded checks MDM enrollments"]
    C --> D{"Refresh task found?"}
    D -->|Yes| E["Request a Declared Configuration refresh"]
    D -->|No| F["Log why the refresh was skipped"]
    E --> G["Wait again and continue scheduling"]
    F --> G

    classDef start fill:#16395B,stroke:#16395B,color:#FFFFFF
    classDef check fill:#FFF4D8,stroke:#BF8625,color:#513B12
    classDef action fill:#EDF5FE,stroke:#6496C8,color:#153552
    classDef result fill:#E0F5EF,stroke:#268271,color:#114D42
    classDef skip fill:#F4F5F7,stroke:#909BA8,color:#374959
    class A start
    class D check
    class B,C,E action
    class G result
    class F skip
```

## Evidence

| Method | Previous IL bytes | Current IL bytes |
| --- | --- | --- |
| `InventoryService::OnCustomCommand` | 1 | 203 |
| `InventoryServiceActivationContract::TryExecute` | Absent | 167 |
| `InventoryService::QueueSoftwareComplianceCollection` | Absent | 173 |
| `InventoryAgent::TriggerDataUpload` | 1,976 | 2,740 |
| `SoftwareComplianceEvaluationCoordinator::EvaluateForCurrentRun` | Absent | 483 |
| `SoftwareComplianceEvaluationCoordinator::EvaluateAndPersist` | Absent | 227 |
| `SoftwareComplianceUploaderClient::TriggerUpload` | Absent | 1,061 |
| `DeviceQueryExecutionService::Execute` | Absent | 631 |
| `DeclaredConfigurationRefreshTrigger::TriggerOnceIfNeeded` | Absent | 325 |

The launcher and service copies of `InventoryServiceActivationContract::TryExecute` both contain command 240. The service tests the same value in `OnCustomCommand`. The two `CustomCommands` settings in `appsettings.json` are `MaxSoftwareComplianceCommandsPerWindow` and `SoftwareComplianceCommandWindowInMinutes`.

`DeviceQueryExecutionService::CreateDefault` constructs `InventoryMetadataReader` with draft files excluded and Pivot files included. The two constructor parameters are documented in `Microsoft.Intune.InventoryMetadata.ResourcesProvider.xml`. `DeviceQueryPipeServer` calls the execution service and `DeviceQueryWireTableConverter::ToResponse` converts the result.

Of the 5,778 added method bodies, 4,126 come from `Newtonsoft.Json.dll` and 737 from `PivotParser.dll`. Those two dependencies explain most of the increase.

Across 26 MSI tables, 149 rows changed when matched by primary key. The counts include added and removed keys. In `Upgrade`, replacing three version ranges counts as three removals and three additions.

`Component` 3 · `CreateFolder` 1 · `CustomAction` 6 · `Directory` 6 · `FeatureComponents` 3 · `File` 92 · `Media` 1 · `MsiFileHash` 23 · `MsiLockPermissionsEx` 2 · `Property` 2 · `Registry` 4 · `Upgrade` 6.

The managed comparison covers 25,879 → 31,521 method bodies across 51 and 58 assembly files respectively. The agent subset covers 7,805 → 8,558 bodies. Methods match by MSI file key, type, name and signature. A signature change counts as one removal and one addition. Compiler generated methods count too.

<details>
<summary>Verified MSI hashes</summary>

`26.10.17.2000`  
`4728DF956F956C8FEB45561B57C2B04599724F8F83ABB70BEEE0A9B10CAFBCC2`

`26.11.2.1`  
`B1564BE9936C658E77D8DA93C2A958A8A003F26CBD05592E9ACCEAD86D66476A`

</details>

## Uncertainty

The correlation ID points to a Company Portal scenario. It does not identify a Company Portal build, button or live caller. The shared routing key cannot establish that IME sends all Device Query requests to this service. The packages alone cannot establish tenant enablement, successful uploads or a change to the overall Intune compliance state.
