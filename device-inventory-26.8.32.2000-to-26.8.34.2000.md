# Microsoft Device Inventory Agent release notes

`26.8.32.2000` → `26.8.34.2000`

## Summary

An app gets an update. Should that show up as one changed app or as one removal and one new installation?

`26.8.34.2000` adds a way to keep the same `InventoriedAppId` when only the version changes. The agent checks whether the feature is enabled after merging the app inventory and before converting the apps to results.

## What changed

### Facts

| MSI ProductVersion | Blob created UTC | MSI bytes | ProductCode |
| --- | --- | --- | --- |
| [26.8.32.2000](https://extensibilityagent.manage.microsoft.com/extensibilityagent/oemagentmsi/26.8.32.2000/InventoryAdaptorPackaging.msi) | 2026-08-05 | 6,000,640 | `{87CA6399-1B27-4C75-B806-4B2D1F83D303}` |
| [26.8.34.2000](https://extensibilityagent.manage.microsoft.com/extensibilityagent/oemagentmsi/26.8.34.2000/InventoryAdaptorPackaging.msi) | 2026-08-22 | 6,000,640 | `{9D57C35F-8592-473B-B697-233C51C84DCF}` |

Both packages use UpgradeCode `{A9F6E821-BCD5-4E18-9A42-C3F8D7A9B0F2}`. The dates come from the package metadata. Tenant rollout dates are unknown.

| Comparison | Modified | Added | Removed |
| --- | --- | --- | --- |
| Payload files by SHA256 | 25 | 0 | 0 |
| Agent methods with IL bodies | 11 | 62 | 7 |
| All managed methods including dependencies | 11 | 62 | 7 |

Both packages contain 94 files. Of those, 69 match byte for byte. All five installer sequence tables match. Six custom actions contain the new version number. After replacing the version in those actions, all 32 rows match.

### Main code/data change

In `26.8.32.2000`, `GetApplicationInventoryForAction` could reuse cached apps or merge new results from the registry and Package Manager. The earlier method had no `EntityIdStabilizer` step.

In `26.8.34.2000`, the method checks `ApplicationInventoryStableEntityIdFlight` and an internal override. When either is true, the app list has entries and this batch has not already been processed, the agent calls `StabilizeEntityIds`.

The new code removes version information from the display name where possible. It groups apps by normalized name, publisher, architecture and install scope user ID. Within each group it sorts by parsed version and uses additional fields to break ties. It then calculates a checksum from the group fields and the sorted position.

## Why it matters

### Facts

The raw version still helps determine the sort order. The final checksum uses the index. `CloneWithInventoriedAppId` writes the new identifier into a copy of the app record and the method replaces the entry at its original list position.

The shipped `AppInventorySettings.ForceStableEntityIds` value is `false`. In the service initialization path, the third argument to `ApplicationInventoryDataManager.Configure` is also a literal `false`. The XML describes the override as a debugging aid.

### Interpretation

Take a device with one copy of Example Editor. When `Example Editor 4.1` becomes `Example Editor 4.2`, both names can normalize to `Example Editor`. If the rest of the group key stays the same, the entry keeps index zero. The uploader can then treat it as an update to an existing app.

With two versions installed side by side, removing one can change the position of the other. The index matters when interpreting a change in ID.

## Changed components

### MSI/package

The file list is unchanged. `InventoryService.exe` moves from `6.2608.32.2000` to `6.2608.34.2000`. The installer advances the product and upgrade versions.

### App collection and upload

`Microsoft.Intune.ExtensibilityAgent.Common.dll` adds the stabilizer and reports how many registry entries it skipped because their data was missing or invalid. `AllowedListEcs` adds the stable ID feature. `AppInventoryUploaderClient::ComputeDataToUpload` adds separate counters for new entities, checksum changes, retries and deletions.

### Payload refresh

| File | 26.8.32.2000 bytes | 26.8.34.2000 bytes |
| --- | --- | --- |
| `Microsoft.Intune.ExtensibilityAgent.Common.dll` | 419,704 | 430,416 |
| `Microsoft.Intune.Inventory.Flighting.Library.dll` | 45,432 | 45,904 |
| `Microsoft.Intune.Inventory.Service.Library.dll` | 256,376 | 256,376 |
| `Microsoft.Intune.Inventory.Uploader.Client.Library.dll` | 163,152 | 164,176 |
| `appsettings.json` | 1,414 | 1,494 |

## Mermaid function flow

### How the agent decides which ID to use

```mermaid
flowchart TD
    A["GetApplicationInventoryForAction"] --> B["Load cached apps or merge collected apps"]
    B --> C{"Stable IDs enabled?"}
    C -->|No| D["Keep the current IDs"]
    C -->|Yes| E{"New batch with apps to process?"}
    E -->|No| D
    E -->|Yes| F["Normalize names and group matching apps"]
    F --> G["Sort each group and assign positions"]
    G --> H["ComputeStableInventoriedAppId uses the group and position"]
    H --> I["Replace the IDs in the merged list"]
    I --> J["Convert apps to inventory results"]
    D --> J

    classDef start fill:#16395B,stroke:#16395B,color:#FFFFFF
    classDef check fill:#FFF4D8,stroke:#BF8625,color:#513B12
    classDef action fill:#EDF5FE,stroke:#6496C8,color:#153552
    classDef result fill:#E0F5EF,stroke:#268271,color:#114D42
    classDef skip fill:#F4F5F7,stroke:#909BA8,color:#374959
    class A start
    class C,E check
    class B,F,G,H,I action
    class J result
    class D skip
```

## Evidence

| Method | Previous IL bytes | Current IL bytes |
| --- | --- | --- |
| `ApplicationInventoryDataManager::GetApplicationInventoryForAction` | 1,481 | 2,202 |
| `EntityIdStabilizer::StabilizeEntityIds` | Absent | 803 |
| `EntityIdStabilizer::NormalizeAppName` | Absent | 184 |
| `EntityIdStabilizer::ComputeStableInventoriedAppId` | Absent | 138 |
| `AppInventoryUploaderClient::ComputeDataToUpload` | 3,563 | 3,972 |

The new method reads `AppName`, `AppVersion`, `Publisher`, `Architectures` and `InstallScopePlatformUserId`. The checksum input has five parts, including the sorted index. The flight documentation describes the intended effect as replacing a delete and create pair with an upsert. Useful diagnostic markers are `EntityIdStabilization` and `AppInventoryDeltaBreakdown`.

Across 26 MSI tables, 41 rows changed when matched by primary key. The counts include added and removed keys. In `Upgrade`, replacing three version ranges counts as three removals and three additions.

`CustomAction` 6 · `File` 19 · `MsiFileHash` 8 · `Property` 2 · `Upgrade` 6.

The managed comparison covers 25,623 → 25,678 method bodies in 51 assembly files per build. The agent subset covers 7,519 → 7,574 bodies. Methods match by MSI file key, type, name and signature. A signature change counts as one removal and one addition. Compiler generated methods count too.

<details>
<summary>Verified MSI hashes</summary>

`26.8.32.2000`  
`CC15053C3A661F989407D56B8965C308D574A30225C67461350B376B77EE14B9`

`26.8.34.2000`  
`20F9910F1391AA936E19C80A74F21351A4C2ABEC4774EE5C123E9C4B4C4C62B1`

</details>

## Uncertainty

The example illustrates the algorithm. It was not captured on a live device. The MSI cannot establish who has the feature enabled, how often app IDs change in practice or what a reporting service stores.
