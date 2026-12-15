# Microsoft Device Inventory Agent release notes

`26.10.15.2000` → `26.10.17.2000`

## Summary

`26.10.17.2000` changes 22 files. All 25,879 managed method bodies match `26.10.15.2000` after resolving their references.

The installer stamps the new version into its log messages and verification record. The managed code still defines the same collection and upload path, including the setting outcomes added in the previous build.

## What changed

### Facts

| MSI ProductVersion | Blob created UTC | MSI bytes | ProductCode |
| --- | --- | --- | --- |
| [26.10.15.2000](https://extensibilityagent.manage.microsoft.com/extensibilityagent/oemagentmsi/26.10.15.2000/InventoryAdaptorPackaging.msi) | 2026-10-07 | 6,086,656 | `{C1622B12-DE49-4689-9F86-44AE67F5C85D}` |
| [26.10.17.2000](https://extensibilityagent.manage.microsoft.com/extensibilityagent/oemagentmsi/26.10.17.2000/InventoryAdaptorPackaging.msi) | 2026-10-27 | 6,082,560 | `{641413F9-DF0C-43CA-BECB-19223B47DE9C}` |

Both packages use UpgradeCode `{A9F6E821-BCD5-4E18-9A42-C3F8D7A9B0F2}`. The dates come from the package metadata. Tenant rollout dates are unknown.

| Comparison | Modified | Added | Removed |
| --- | --- | --- | --- |
| Payload files by SHA256 | 22 | 0 | 0 |
| Agent methods with IL bodies | 0 | 0 | 0 |
| All managed methods including dependencies | 0 | 0 | 0 |

Both packages contain 98 files. Of those, 76 match byte for byte. All five installer sequence tables match. Six custom actions contain the new version number. After replacing the version in those actions, all 32 rows match.

### Main code/data change

The service library has a different hash and is 40 bytes smaller. Its `RunCollection`, `ProcessSignedPolicies` and `TriggerDataUpload` bodies match the previous build. The same applies to the policy receiver, the setting outcomes database methods and the Software Compliance aggregator.

`InventorySignatureValidationLibrary.dll` is the one changed native file with different bytes in its executable `.text` section. Its size remains 151,888 bytes. All 13 differing bytes there occur in relative address operands on `mov` or `lea` instructions. The corresponding instruction types are unchanged.

## Why it matters

### Facts

| Check | Result |
| --- | --- |
| Managed files with new hashes | 14 |
| Native files with new hashes | 8 |
| Files with new hashes but identical `.text` sections | 11 |
| Added or removed payload files | 0 |
| Changes to `appsettings.json` or the packaged XML documentation | 0 |
| New managed methods, removed methods or changed method bodies | 0 |

Both architecture builds of `InventoryAdaptor.dll` and `ControlConfigAdapter.dll` keep the same executable sections. The three SQLite native file entries also retain matching executable sections.

### Interpretation

If a device starts behaving differently after this update, the MSI version alone gives little reason to attribute it to a new collection schedule or a new Software Compliance evaluator. Compare the effective policy, feature state and local logs from the two runs.

## Changed components

### MSI/package

The installer updates `ProductVersion`, `ProductCode` and the upgrade thresholds. Five actions change the version printed in their messages. The sixth, `VerifyInstallFiles`, updates the version written to `HKLM\SOFTWARE\Microsoft\DeviceInventory\VerifyInstall`.

The install sequence checks the files in both builds. A successful marker establishes that `InventoryService.exe` was present when the check ran. It says nothing about whether the service collected or uploaded data.

### Payload refresh

| File | 26.10.15.2000 bytes | 26.10.17.2000 bytes |
| --- | --- | --- |
| `InventoryService.exe` | 15,184 | 15,224 |
| `Microsoft.Intune.Inventory.Service.Library.dll` | 271,736 | 271,696 |
| `Microsoft.Intune.Inventory.Uploader.Client.Library.dll` | 171,344 | 171,384 |
| `Microsoft.Intune.Inventory.Uploader.SharedDB.Library.dll` | 109,392 | 109,432 |
| `InventoryAdaptor.dll · AMD64` | 698,192 | 698,192 |
| `InventorySignatureValidationLibrary.dll` | 151,888 | 151,888 |

## Mermaid function flow

### What the installer actually verifies

```mermaid
flowchart TD
    A["InstallFiles · 4000"] --> B["InstallServices · 5800"]
    B --> C["VerifyInstallFiles · 5899"]
    C --> D{"InventoryService.exe present?"}
    D -->|Yes| E["Write OK with the current version and time"]
    D -->|No| F["Write FAIL with the current version and time"]
    E --> G["Log the common library check"]
    F --> G
    G --> H["Log pending file rename operations"]
    H --> I["StartServices · 5900"]

    classDef start fill:#16395B,stroke:#16395B,color:#FFFFFF
    classDef check fill:#FFF4D8,stroke:#BF8625,color:#513B12
    classDef action fill:#EDF5FE,stroke:#6496C8,color:#153552
    classDef result fill:#E0F5EF,stroke:#268271,color:#114D42
    classDef skip fill:#F4F5F7,stroke:#909BA8,color:#374959
    class A start
    class D check
    class B,C,E,G,H action
    class I result
    class F skip
```

## Evidence

| Method | Previous IL bytes | Current IL bytes |
| --- | --- | --- |
| `InventoryAgent::RunCollection` | 1,079 | 1,079 |
| `InventoryAgent::ProcessSignedPolicies` | 4,028 | 4,028 |
| `InventoryAgent::TriggerDataUpload` | 1,976 | 1,976 |
| `InventoryUploaderSharedDB::UpdateSettingOutcomes` | 464 | 464 |
| `SoftwareCompliancePolicyAggregator::Aggregate` | 373 | 373 |
| `InventoryService::OnCustomCommand` | 1 | 1 |

`InstallExecuteSequence` places `VerifyInstallFiles` immediately before `StartServices` on the install path. Its command writes to `C:\Windows\TEMP\InventoryInstallVerify.log`. The value in the success branch changes from `OK_26.10.15.2000_…` to `OK_26.10.17.2000_…`. The failure branch changes in the same way.

The managed comparison checked the instructions, resolved operands, local signatures and exception handling regions. Matching sizes alone would not have been sufficient.

Across 26 MSI tables, 34 rows changed when matched by primary key. The counts include added and removed keys. In `Upgrade`, replacing three version ranges counts as three removals and three additions.

`CustomAction` 6 · `File` 15 · `MsiFileHash` 5 · `Property` 2 · `Upgrade` 6.

The managed comparison covers 25,879 method bodies per build in 51 assembly files per build. The agent subset covers 7,805 bodies per build. Methods match by MSI file key, type, name and signature. A signature change counts as one removal and one addition. Compiler generated methods count too.

<details>
<summary>Verified MSI hashes</summary>

`26.10.15.2000`  
`4BBD6D068DC110933C770843EE1D5ED07576C916FBE8179B885A2D834ED29C6D`

`26.10.17.2000`  
`4728DF956F956C8FEB45561B57C2B04599724F8F83ABB70BEEE0A9B10CAFBCC2`

</details>

## Uncertainty

The native address changes are consistent with a different build layout. The purpose of the release and the runtime behavior of every native function remain unverified. No specific fix can be attributed to this build from these files alone.
