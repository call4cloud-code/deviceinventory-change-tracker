# Intune Device Inventory Release Note Tracker

The Intune Device Inventory Release Note Tracker is a community driven project that tracks visible changes between Microsoft Intune Device Inventory agent releases.

The goal is simple: make Device Inventory changes easier to understand.

Microsoft updates the Device Inventory agent regularly, but not every change is easy to spot from the outside. Sometimes a new version only contains small packaging changes. Other versions introduce changes to inventory providers, adapters, configuration files or the way inventory data is collected and processed.

This repository collects those findings in one place.

## Why this matters

Device Inventory is becoming an increasingly important part of the Intune architecture.

The Device Inventory agent collects information from managed Windows devices, providing Intune with visibility into device properties and configuration.

When the Device Inventory agent changes, it can affect which information is collected, how that information is gathered and how it is processed before being reported to Intune.

Tracking those changes helps with:

* Understanding what changed between Device Inventory releases
* Identifying new inventory providers and adapters
* Identifying changes to supported inventory properties
* Understanding changes in inventory collection and processing
* Identifying potential performance and reliability improvements
* Connecting new components to existing Intune functionality
* Building better troubleshooting context before issues appear

Knowing that nothing major changed can be just as helpful as finding a new code path.

## What you will find here

Each release note focuses on what changed, why it may matter and which components were affected.

The release notes may include:

* A summary of the version comparison
* MSI installer and custom action changes
* Added, modified and removed payload files
* Changes to managed DLLs and functions
* Agent service and component changes
* Inventory provider and adapter changes
* Changes to supported inventory properties
* Configuration and XML changes
* Inventory collection and processing logic
* Function and flow explanations
* Mermaid diagrams explaining changed code paths
* Potential impact on existing Intune environments
* Components and functionality that did not change
* Uncertainty and recommended validation

## Version history

| Version comparison | Release notes |
| --- | --- |
| 26.10.17.2000 → 26.11.2.1 | [View changes](device-inventory-26.10.17.2000-to-26.11.2.1.md) |
| 26.10.15.2000 → 26.10.17.2000 | [View changes](device-inventory-26.10.15.2000-to-26.10.17.2000.md) |
| 26.9.22.2000 → 26.10.15.2000 | [View changes](device-inventory-26.9.22.2000-to-26.10.15.2000.md) |
| 26.8.34.2000 → 26.9.22.2000 | [View changes](device-inventory-26.8.34.2000-to-26.9.22.2000.md) |
| 26.8.32.2000 → 26.8.34.2000 | [View changes](device-inventory-26.8.32.2000-to-26.8.34.2000.md) |
| 26.8.32.2000 | [Baseline analysis](device-inventory-26.8.32.2000-baseline.md) |

## How to read the release notes

Each release note should be read as a technical investigation.

The findings are based on observable package differences and technical analysis. Where possible, observed changes are connected to existing Device Inventory functionality to explain how they might affect managed devices.

An important distinction is made between:

* Observed changes
* Interpretation of those changes
* Confirmed behaviour through runtime testing

A new inventory provider does not automatically mean that Intune is already collecting information through that provider.

Similarly, a new property in an inventory configuration file does not automatically mean that the property is available in the Intune admin center.

Additional testing may be needed before drawing conclusions.

## Who is this repository for?

This repository is intended for anyone who wants to better understand what happens inside the Intune Device Inventory agent.

This includes:

* Intune administrators
* Endpoint and workplace engineers
* Reporting and inventory specialists
* Support engineers
* Consultants
* MVPs and community researchers
* Anyone troubleshooting Device Inventory related behaviour

## Community purpose

The purpose of this repository is to make Device Inventory changes more visible, easier to understand and easier to discuss.

If a release introduces something interesting, the community can use these findings as a starting point for further investigation, validation and testing.

This is an independent community project maintained by Rudy Ooms, Microsoft MVP.

## Related projects

Device Inventory is not the only component Microsoft updates regularly.

The following repositories track changes in other Intune agents and applications:

* [Intune Management Extension Change Tracker](https://github.com/call4cloud-code/IME-Change-Tracker)
* [Endpoint Privilege Management Change Tracker](https://github.com/call4cloud-code/epm-change-tracker)
* [Company Portal Change Tracker](https://github.com/call4cloud-code/CompanyPortal-Tracker)

More technical investigations can be found on [Call4Cloud](https://call4cloud.nl).

## Important note

This repository is not official Microsoft documentation and is not intended to replace it.

The investigations are based on observable package differences. They do not expose secrets, customer data, tenant data or private Microsoft source code.

Not every internal change has a confirmed customer impact, and the presence of new functionality does not necessarily mean that Microsoft has enabled it in your tenant.

Use these notes as investigation material, not as final proof of product behaviour.

## License

This project is licensed under the [MIT License](LICENSE).
