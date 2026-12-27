# Intune Device Inventory Change Tracker

What actually changes when Microsoft releases a new version of the Intune Device Inventory agent?

This repository tracks changes between different versions of the Device Inventory agent to provide insight into what Microsoft has added, changed, improved or removed.

With Device Inventory becoming an increasingly important part of the Intune architecture, understanding what happens inside this agent becomes even more relevant.

## What is being tracked?

Each version comparison can include:

* Agent components and services
* Inventory collection logic
* Inventory providers and adapters
* Supported inventory properties
* Configuration and XML changes
* MSI installer changes
* Managed code and logic changes
* Added, modified and removed files
* Technical flows explaining how components work together
* Potential impact on existing Intune environments

The goal is not just to identify what changed, but also to explain why it might matter.

## Version history

| Version | Release notes |
| --- | --- |
| 26.11.2.1 | [View changes](device-inventory-26.10.17.2000-to-26.11.2.1.md) |
| 26.10.17.2000 | [View changes](device-inventory-26.10.15.2000-to-26.10.17.2000.md) |
| 26.10.15.2000 | [View changes](device-inventory-26.9.22.2000-to-26.10.15.2000.md) |
| 26.9.22.2000 | [View changes](device-inventory-26.8.34.2000-to-26.9.22.2000.md) |
| 26.8.34.2000 | [View changes](device-inventory-26.8.32.2000-to-26.8.34.2000.md) |
| 26.8.32.2000 | [Baseline analysis](device-inventory-26.8.32.2000-baseline.md) |

## About this project

This is an independent community project maintained by Rudy Ooms, Microsoft MVP.

The findings are based on comparisons of Device Inventory agent packages. Observed changes are separated from interpretation wherever possible.

These are not official Microsoft release notes. The presence
of a change in the agent does not necessarily mean that the
corresponding functionality is available in your tenant.

## Related projects

* [Intune Management Extension Change Tracker](https://github.com/call4cloud-code/IME-Change-Tracker)
* [Endpoint Privilege Management Change Tracker](https://github.com/call4cloud-code/epm-change-tracker)
* [Call4Cloud](https://call4cloud.nl)
* [Is Intune Down?](https://isintunedown.com)

## License

This project is licensed under the [MIT License](LICENSE).
