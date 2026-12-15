# Microsoft Device Inventory Agent release notes

`26.9.22.2000` → `26.10.15.2000`

## Summary

When an inventory field is empty, how do you tell whether the setting applied to the device or the collection failed?

`26.10.15.2000` adds a way to send the outcome of an individual setting alongside the inventory data. It also introduces Software Compliance definitions. The agent can read those definitions and group matching detection rules in this build.

## What changed

### Facts

| MSI ProductVersion | Blob created UTC | MSI bytes | ProductCode |
| --- | --- | --- | --- |
| [26.9.22.2000](https://extensibilityagent.manage.microsoft.com/extensibilityagent/oemagentmsi/26.9.22.2000/InventoryAdaptorPackaging.msi) | 2026-09-08 | 6,041,600 | `{281AE6A4-184E-4599-AF5C-DFD193E05E26}` |
| [26.10.15.2000](https://extensibilityagent.manage.microsoft.com/extensibilityagent/oemagentmsi/26.10.15.2000/InventoryAdaptorPackaging.msi) | 2026-10-07 | 6,086,656 | `{C1622B12-DE49-4689-9F86-44AE67F5C85D}` |

Both packages use UpgradeCode `{A9F6E821-BCD5-4E18-9A42-C3F8D7A9B0F2}`. The dates come from the package metadata. Tenant rollout dates are unknown.

| Comparison | Modified | Added | Removed |
| --- | --- | --- | --- |
| Payload files by SHA256 | 71 | 0 | 0 |
| Agent methods with IL bodies | 37 | 232 | 99 |
| All managed methods including dependencies | 51 | 244 | 141 |

Both packages contain 98 files. Of those, 27 match byte for byte. All five installer sequence tables match. Six custom actions contain the new version number. After replacing the version in those actions, all 32 rows match.

### Main code/data change

#### Setting outcomes

`InventoryAgent::RunCollection` checks `DeviceInventorySettingOutcomesFlight`. The collection code can attach `NotApplicable` or `Error` to a setting definition ID. After `UpdateUploaderData`, the new branch calls `UpdateUploaderSettingOutcomes`.

The shared database stores these results in `InventoryUploaderEntitySetSettingOutcomes`. It sorts and serializes the outcomes, calculates a checksum and tracks `NeedsUpload`. The uploader can attach those outcomes to an entity set and mark them as uploaded.

#### Software Compliance

`ProcessSignedPolicies` recognizes `SoftwareComplianceMetadata`. It validates the policy and passes the definitions to `SoftwareCompliancePolicyAggregator::Aggregate`.

| Policy field | Values in this build |
| --- | --- |
| Intent | `Required` or `Prohibited` |
| Detection type | `MsiProductCode` or `PackageFullName` |
| Detector identity | Detection type plus normalized value |
| Attribution | The source policy and software definition associated with the detector |

For a valid MSI product code the agent formats the GUID with braces and converts it to uppercase. Two policies that use different casing for the same product code can share a detector. The aggregator keeps the link back to each policy.

## Why it matters

### Facts

There are two distinct feature definitions. `DeviceInventorySettingOutcomesFlight` is checked in `RunCollection`. `SoftwareComplianceEvaluationFlight` appears in the feature definitions and allowed list. The signed policy path in this build aggregates definitions and logs the number of unique detectors.

The `SoftwareComplianceEvaluationCoordinator`, `SoftwareComplianceSnapshot` database table and `SoftwareComplianceUploaderClient` are absent from this package.

### Interpretation

A setting that does not apply and a setting that returned an error can both leave the same empty field. The new outcome gives the service a way to tell those cases apart. Whether a report displays the reason depends on what the service and portal do with it.

For Software Compliance, the key milestone here is reading the policy. Counting unique detectors does not tell you whether the device has the required app.

## Changed components

### MSI/package

All 98 file keys remain in place. The service file version moves from `6.2609.22.2000` to `6.2610.15.2000`. The payload includes a SQLitePCLRaw update from `2.1.10.2445` to `2.1.12.3116`.

### Policy delivery

`HarvesterPolicyReceiverServer` adds `RequestPipeServerRestart`, `IsCurrentPipeRestartRequest` and `StartPipeRestartWorker`. New native adaptor diagnostics describe short writes and a retry that refreshes the pipe name and reconnects. That is evidence of work on policy delivery. The exact retry count and the effect on devices are unverified.

### Payload refresh

| File | 26.9.22.2000 bytes | 26.10.15.2000 bytes |
| --- | --- | --- |
| `Microsoft.Intune.Inventory.Service.Library.dll` | 256,888 | 271,736 |
| `Microsoft.Intune.Inventory.Uploader.Client.Library.dll` | 165,240 | 171,344 |
| `Microsoft.Intune.Inventory.Uploader.SharedDB.Library.dll` | 96,592 | 109,392 |
| `Microsoft.Intune.ExtensibilityAgent.Common.dll` | 443,256 | 465,784 |
| `Microsoft.Intune.InventoryMetadata.Common.dll` | 518,992 | 521,592 |
| `InventoryAdaptor.dll · AMD64` | 693,072 | 698,192 |

## Mermaid function flow

### How a setting outcome reaches the upload

```mermaid
flowchart TD
    A["RunCollection checks the setting outcomes feature"] --> B["Harvest the selected settings"]
    B --> C{"Outcome tracking enabled?"}
    C -->|No| D["Continue with the inventory upload"]
    C -->|Yes| E["Collect setting IDs and recorded outcomes"]
    E --> F["UpdateUploaderSettingOutcomes groups them by entity set"]
    F --> G["Save outcomes and checksum in the shared database"]
    G --> H{"Pending outcomes for this category?"}
    H -->|Yes| I["Attach outcomes to the upload"]
    H -->|No| D
    I --> J["Track the upload result"]

    classDef start fill:#16395B,stroke:#16395B,color:#FFFFFF
    classDef check fill:#FFF4D8,stroke:#BF8625,color:#513B12
    classDef action fill:#EDF5FE,stroke:#6496C8,color:#153552
    classDef result fill:#E0F5EF,stroke:#268271,color:#114D42
    class A start
    class C,H check
    class B,E,F,G,I action
    class D,J result
```

### What happens to a Software Compliance policy

```mermaid
flowchart TD
    A["ProcessSignedPolicies reads the setting"] --> B{"SoftwareComplianceMetadata?"}
    B -->|No| C["Continue with other inventory settings"]
    B -->|Yes| D["Validate and collect the software definitions"]
    D --> E["Normalize each detection value"]
    E --> F{"Detector already present?"}
    F -->|No| G["Create a detector"]
    F -->|Yes| H["Reuse the detector"]
    G --> I["Record which policy and app use it"]
    H --> I
    I --> J["Log definition and unique detector counts"]

    classDef start fill:#16395B,stroke:#16395B,color:#FFFFFF
    classDef check fill:#FFF4D8,stroke:#BF8625,color:#513B12
    classDef action fill:#EDF5FE,stroke:#6496C8,color:#153552
    classDef result fill:#E0F5EF,stroke:#268271,color:#114D42
    classDef skip fill:#F4F5F7,stroke:#909BA8,color:#374959
    class A start
    class B,F check
    class D,E,G,H,I action
    class J result
    class C skip
```

## Evidence

| Method | Previous IL bytes | Current IL bytes |
| --- | --- | --- |
| `InventoryAgent::RunCollection` | 1,010 | 1,079 |
| `InventoryAgent::UpdateUploaderSettingOutcomes` | Absent | 252 |
| `InventoryUploaderSharedDB::UpdateSettingOutcomes` | Absent | 464 |
| `InventoryAgent::ProcessSignedPolicies` | 4,649 | 4,028 |
| `SoftwareCompliancePolicyAggregator::Aggregate` | Absent | 373 |
| `HarvesterPolicyReceiverServer::RequestPipeServerRestart` | Absent | 220 |

The SQL in `UpdateSettingOutcomes` uses `Category` and `EntitySetId` as the conflict key. When the checksum differs, the update sets `NeedsUpload` to 1. `InventoryUploaderClient::UploadData` reads the category outcomes and calls `MarkSettingOutcomesUploaded`. `ComputeDataToUpload` calls `UploadDataEntitySet::SetSettingOutcomes`.

The two `ProcessSignedPolicies` bodies have different signatures. The size comparison pairs them by purpose. The counts above record the signature change as a removal and an addition.

Across 26 MSI tables, 89 rows changed when matched by primary key. The counts include added and removed keys. In `Upgrade`, replacing three version ranges counts as three removals and three additions.

`CustomAction` 6 · `File` 58 · `MsiFileHash` 17 · `Property` 2 · `Upgrade` 6.

The managed comparison covers 25,776 → 25,879 method bodies in 51 assembly files per build. The agent subset covers 7,672 → 7,805 bodies. Methods match by MSI file key, type, name and signature. A signature change counts as one removal and one addition. Compiler generated methods count too.

<details>
<summary>Verified MSI hashes</summary>

`26.9.22.2000`  
`897C8C590C85AD4FD48CAE483D58162524B84B58F805E615866F0A33CCC9C1D9`

`26.10.15.2000`  
`4BBD6D068DC110933C770843EE1D5ED07576C916FBE8179B885A2D834ED29C6D`

</details>

## Uncertainty

The MSI does not establish a tenant rollout or show a portal report. This comparison found no complete Software Compliance evaluation and upload path in this build. Native diagnostics alone cannot establish that a specific policy delivery issue was fixed.
