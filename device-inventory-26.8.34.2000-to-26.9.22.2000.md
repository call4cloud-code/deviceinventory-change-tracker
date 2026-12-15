# Microsoft Device Inventory Agent release notes

`26.8.34.2000` → `26.9.22.2000`

## Summary

`26.9.22.2000` gives the agent two new ways to answer an inventory request. It can read properties from files and it can query Windows event logs.

The important change is in `ActionProcessorFactory`. The previous build knew about file paths for other work. This build maps two new inventory actions to processors that return properties.

## What changed

### Facts

| MSI ProductVersion | Blob created UTC | MSI bytes | ProductCode |
| --- | --- | --- | --- |
| [26.8.34.2000](https://extensibilityagent.manage.microsoft.com/extensibilityagent/oemagentmsi/26.8.34.2000/InventoryAdaptorPackaging.msi) | 2026-08-22 | 6,000,640 | `{9D57C35F-8592-473B-B697-233C51C84DCF}` |
| [26.9.22.2000](https://extensibilityagent.manage.microsoft.com/extensibilityagent/oemagentmsi/26.9.22.2000/InventoryAdaptorPackaging.msi) | 2026-09-08 | 6,041,600 | `{281AE6A4-184E-4599-AF5C-DFD193E05E26}` |

Both packages use UpgradeCode `{A9F6E821-BCD5-4E18-9A42-C3F8D7A9B0F2}`. The dates come from the package metadata. Tenant rollout dates are unknown.

| Comparison | Modified | Added | Removed |
| --- | --- | --- | --- |
| Payload files by SHA256 | 65 | 4 | 0 |
| Agent methods with IL bodies | 30 | 116 | 18 |
| All managed methods including dependencies | 33 | 116 | 18 |

The file count changes from 94 to 98. Of those, 29 match byte for byte. All five installer sequence tables match. Six custom actions contain the new version number. After replacing the version in those actions, all 32 rows match.

### Main code/data change

`ActionProcessorFactory::GetActionProcessor` now recognizes `FileSystemGetPropertiesAction` and `EventLogGetPropertiesAction`. Each has a metadata type, a property model and a processor.

| Request | What the processor does | Example properties |
| --- | --- | --- |
| File system | Resolve a file, folder or wildcard path. Read the selected properties up to `MaxFiles`. | `FileName`, `SizeBytes`, `FileVersion`, `ProductVersion` |
| Windows Event Log | Use the supplied XPath query or build one from the filter fields. Read records up to `MaxEvents`. | `EventId`, `ProviderName`, `TimeCreated`, `Message` |

The new `OnDemandCollectionEvent` model describes collection on request without a schedule. Its presence does not tell us which client will request it.

## Why it matters

### Facts

`BuildXPathQuery` returns a supplied XPath expression before it looks at provider, event IDs, level and time window. A separate `XPathExpression` on a property selects a value from the XML of an individual event.

The file processor uses `ResolvePaths`, `ExtractFileProperties` and `GetFilePropertyValue`. The previous package has no matching processor or factory mapping for this action.

### Interpretation

If the wrong events come back, the first place to look is the query that selected the records. If the right events come back with one field missing, check how the processor extracts that field. Those two XPath values do different jobs.

For files, the device can answer a question such as “Which product version is on disk?” from the file itself. That differs from reading the version recorded by an installer.

## Changed components

### MSI/package

Four new file entries put `CoreLib.dll` and `TelemetryLib.dll` in the AMD64 and ARM64 InventoryAdaptor components. Copies of these libraries already existed elsewhere in the previous MSI. The file version of `InventoryAdaptor.dll` stays at `10.0.10011.16384` on both architectures even though the binaries change.

### Policy delivery and upload diagnostics

The native adaptor adds diagnostics for policy receipt, parsing, connecting to the Harvester pipe and writing the policy. Examples include `InventoryAdaptorPolicyReceived`, `InventoryAdaptorPolicyParseFailure` and `InventoryAdaptorPipeWriteFailure`.

The device, app and custom uploaders now distinguish errors eligible for another attempt from errors still waiting. Look for `ErrorEntitiesEligibleForRetryCount`, `ErrorEntitiesWaitingForRetryCount` and `WhenShouldRetryNextUtc`. File path and command processing also gain additional input checks.

### Payload refresh

| File | 26.8.34.2000 bytes | 26.9.22.2000 bytes |
| --- | --- | --- |
| `InventoryAdaptor.dll · AMD64` | 653,656 | 693,072 |
| `InventoryAdaptor.dll · ARM64` | 649,592 | 686,968 |
| `Microsoft.Intune.ExtensibilityAgent.Common.dll` | 430,416 | 443,256 |
| `Microsoft.Intune.InventoryMetadata.Common.dll` | 507,728 | 518,992 |
| `Microsoft.Intune.Inventory.Uploader.Client.Library.dll` | 164,176 | 165,240 |

## Mermaid function flow

### Where the requested properties come from

```mermaid
flowchart TD
    A["ActionProcessorFactory selects a processor"] --> B{"Which action was requested?"}
    B -->|File system| C["Resolve file and folder paths"]
    C --> D["Read matches up to MaxFiles"]
    D --> E["Extract selected file properties"]
    B -->|Event log| F{"Custom XPath supplied?"}
    F -->|Yes| G["Use the supplied query"]
    F -->|No| H["Build XPath from event filters"]
    G --> I["Read records up to MaxEvents"]
    H --> I
    I --> J["Extract event fields or values from XML"]
    J --> K["Return the action result"]
    E --> K

    classDef start fill:#16395B,stroke:#16395B,color:#FFFFFF
    classDef check fill:#FFF4D8,stroke:#BF8625,color:#513B12
    classDef action fill:#EDF5FE,stroke:#6496C8,color:#153552
    classDef result fill:#E0F5EF,stroke:#268271,color:#114D42
    class A start
    class B,F check
    class C,D,E,G,H,I,J action
    class K result
```

## Evidence

| Method | Previous IL bytes | Current IL bytes |
| --- | --- | --- |
| `ActionProcessorFactory::GetActionProcessor` | 827 | 875 |
| `FileSystemGetPropertiesActionProcessor::ProcessAction` | Absent | 504 |
| `EventLogGetPropertiesActionProcessor::ProcessAction` | Absent | 561 |
| `EventLogGetPropertiesAction::BuildXPathQuery` | Absent | 467 |
| `InventoryUploaderClient::ShouldFailureBeRetried` | 157 | 209 |

The type definitions are in `Microsoft.Intune.InventoryMetadata.Common.dll` and its XML documentation. The factory and both processors are in `Microsoft.Intune.ExtensibilityAgent.Common.dll`. All three `ShouldFailureBeRetried` methods grow from 157 to 209 IL bytes. Their new diagnostic text includes the retry count.

Across 26 MSI tables, 120 rows changed when matched by primary key. The counts include added and removed keys. In `Upgrade`, replacing three version ranges counts as three removals and three additions.

`CustomAction` 6 · `File` 89 · `Media` 1 · `MsiFileHash` 16 · `Property` 2 · `Upgrade` 6.

The managed comparison covers 25,678 → 25,776 method bodies in 51 assembly files per build. The agent subset covers 7,574 → 7,672 bodies. Methods match by MSI file key, type, name and signature. A signature change counts as one removal and one addition. Compiler generated methods count too.

<details>
<summary>Verified MSI hashes</summary>

`26.8.34.2000`  
`20F9910F1391AA936E19C80A74F21351A4C2ABEC4774EE5C123E9C4B4C4C62B1`

`26.9.22.2000`  
`897C8C590C85AD4FD48CAE483D58162524B84B58F805E615866F0A33CCC9C1D9`

</details>

## Uncertainty

The new processors prove the agent has these collection paths. They cannot establish which settings the Intune portal offers or which requests a tenant can send. Extra retry logging alone does not establish a different retry interval. Native adaptor findings are limited to the packaged files and their diagnostic strings.
