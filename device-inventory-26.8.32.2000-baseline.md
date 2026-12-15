# Microsoft Device Inventory Agent release notes

`26.8.32.2000` · **Baseline**

## Summary

Why does `appsettings.json` mention both five minutes and four hours? The service checks its schedule and decides whether it has work to do. A scheduler check alone tells you very little about when Intune will receive a new value.

`26.8.32.2000` is the oldest complete package in this series. It gives us a starting point for the five comparisons that follow.

## What the baseline contains

### Facts

| MSI ProductVersion | Blob created UTC | MSI bytes | ProductCode |
| --- | --- | --- | --- |
| [26.8.32.2000](https://extensibilityagent.manage.microsoft.com/extensibilityagent/oemagentmsi/26.8.32.2000/InventoryAdaptorPackaging.msi) | 2026-08-05 | 6,000,640 | `{87CA6399-1B27-4C75-B806-4B2D1F83D303}` |

The package uses UpgradeCode `{A9F6E821-BCD5-4E18-9A42-C3F8D7A9B0F2}`. The date comes from the package metadata. Tenant rollout dates are unknown.

The MSI defines 32 custom actions and 59 entries in `InstallExecuteSequence`. It registers `InventoryService` as an automatic service running under `LocalSystem`.

### Collection and upload

`InventoryService::InitializeInventoryAgentService` reads separate values for the scheduler, refresh and fallback intervals. It creates the policy receiver, the shared uploader database and the inventory agent.

`InventoryAgent::CollectionScheduler` can reach `RunCollection` through the normal schedule, an aggressive scan or a Collect Now request. Once a run starts, the agent can filter policies by scope, collect data, update the local uploader database and ask the uploaders to send their results.

## Why it matters

### Facts

| Setting in `FrequencySettings` | Shipped value |
| --- | --- |
| `SchedulerIntervalInMinutes` | 5 minutes |
| `RefreshRateInMinutes` | 240 minutes |
| `FallbackRefreshRateInMinutes` | 1,440 minutes |
| `AggressiveScanIntervalInMinutes` | 30 minutes |
| `AggressiveScanExpiryHours` | 24 hours |

`InitialHarvestingRandomTimeEnabled` is `true`. The file sets `InventoryTriggers.TriggerCollectionEnabled` to `false`. The package also contains a separate `TriggerCollectionFlight` definition.

### Interpretation

If the service wakes up and the portal still shows yesterday’s value, start by checking whether the agent actually ran a collection for that setting. Then look for the local data update and the upload result. Those are separate events.

## Components

### MSI/package

The MSI places `InventoryAdaptor.dll` and `InventoryService.exe` in separate folders. It includes AMD64 and ARM64 adaptor components. The service executable has file version `6.2608.32.2000`.

### Inventory, app inventory and custom inventory

`TriggerDataUpload` contains separate calls for inventory, application inventory and custom inventory. The app and custom paths check feature state. The signed policy path already contains handling for STIG audit settings, including a branch that skips persisting and uploading the harvested values.

### Payload

| File | 26.8.32.2000 bytes |
| --- | --- |
| `InventoryService.exe` | 15,224 |
| `InventoryAdaptor.dll · AMD64` | 653,648 |
| `InventoryAdaptor.dll · ARM64` | 649,552 |
| `Microsoft.Intune.Inventory.Service.Library.dll` | 256,376 |
| `Microsoft.Intune.ExtensibilityAgent.Common.dll` | 419,704 |
| `Microsoft.Intune.Inventory.Uploader.Client.Library.dll` | 163,152 |
| `Microsoft.Intune.Inventory.Uploader.SharedDB.Library.dll` | 96,632 |

## Mermaid function flow

### How a collection reaches the uploader

```mermaid
flowchart TD
    A["CollectionScheduler checks the schedule and pending work"] --> B{"Is collection due or requested?"}
    B -->|No| C["Wait for the next check"]
    B -->|Yes| D["RunCollection selects the policy scope"]
    D --> E["Harvest applicable data and process signed policies"]
    E --> F["UpdateUploaderData writes eligible results locally"]
    F --> G["TriggerDataUpload"]
    G --> H["Device inventory"]
    G -->|If enabled| I["Application inventory"]
    G -->|If enabled| J["Custom inventory"]

    classDef start fill:#16395B,stroke:#16395B,color:#FFFFFF
    classDef check fill:#FFF4D8,stroke:#BF8625,color:#513B12
    classDef action fill:#EDF5FE,stroke:#6496C8,color:#153552
    classDef result fill:#E0F5EF,stroke:#268271,color:#114D42
    classDef skip fill:#F4F5F7,stroke:#909BA8,color:#374959
    class A start
    class B check
    class D,E,F,G action
    class H,I,J result
    class C skip
```

## Evidence

| Method | Current IL bytes |
| --- | --- |
| `InventoryService::InitializeInventoryAgentService` | 637 |
| `InventoryAgent::RunCollection` | 1,010 |
| `InventoryAgent::ProcessSignedPolicies` | 4,649 |
| `InventoryAgent::TriggerDataUpload` | 1,948 |

The timing values come from `appsettings.json`. The scheduler calls appear in `InventoryAgent+<CollectionScheduler>d__111::MoveNext`. The startup identity and mode come from `ServiceInstall`. The MSI records the display name as `Microsoft Device Inventory Agent`.

The baseline covers 94 payload files and 51 managed assemblies with 25,623 method bodies. Of these, 7,519 bodies are in the 10 agent assemblies.

<details>
<summary>Verified MSI hashes</summary>

`26.8.32.2000`  
`CC15053C3A661F989407D56B8965C308D574A30225C67461350B376B77EE14B9`

</details>

## Uncertainty

No earlier complete MSI was available for comparison. These components already exist in this build. Their original introduction dates and the time it takes a tenant to display new inventory cannot be established from the installer.
