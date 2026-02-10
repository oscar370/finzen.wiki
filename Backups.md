## Data Backup and Synchronization

Finzen implements a local-first backup system designed to mirror the application's internal database directly to the user's device. This process ensures data redundancy and portability without the intervention of external servers.

### Functional Overview

The system operates through two primary methods:

* **Automatic Synchronization:** When a compatible environment is detected, the application can link to a specific local file. Once established, changes made within the interface are periodically synchronized to the selected JSON file.
* **Manual Export:** Users can generate a point-in-time snapshot of their entire database. This action triggers a manual download of a JSON file containing all accounts, transactions, and categories.

### System Compatibility

The automatic backup feature relies on modern web standards for file system access. Compatibility varies depending on the browser engine and security protocols:

* **Supported Environments:** Automatic synchronization is fully operational in Chromium-based browsers (such as Google Chrome and Microsoft Edge).
* **Testing and Validation:** The automated backup workflow has been extensively tested on Google Chrome, covering both desktop and mobile versions to ensure consistent write operations.
* **Limitations:** Browsers such as Firefox and Safari currently do not support the necessary APIs for automated file writing. In these environments, the application remains fully functional, but users must utilize the manual export feature to secure their data externally.

### Operational Requirements

To ensure the integrity of the backup process, the following conditions must be met:

1. **Permissions:** The user must explicitly grant read and write permissions to the application for the chosen directory or file when prompted by the browser.
2. **Active Session:** Automated synchronization occurs while the application is active; any changes made offline are queued and synchronized once the session is re-established in a compatible browser.