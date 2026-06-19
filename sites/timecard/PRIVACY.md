# Privacy Policy

**Effective Date:** June 19, 2026

## About the App

Field Timecard is a mobile app for field personnel that captures time card data and synchronizes with dispatch systems. It is available for iOS and Android.

## Data Collection

**Field Timecard collects only the data necessary to perform its function as a time card tool.**

All data is stored on your device and synchronized with your employer's backend systems over an authenticated, encrypted connection. The app does not share data with any third parties.

## Local Data Storage

When you use Field Timecard, the following data is stored locally on your device:

- **Time Card Records**: Work orders, task assignments, start/stop timestamps, and reported hours
- **Authentication Tokens**: Session credentials issued by your employer's identity provider (Active Directory)
- **Pending Sync Queue**: Outbox records awaiting upload when connectivity is restored

This data is stored in a local SQLite database within the app's sandboxed data directory (not accessible by other apps).

## Network Access

Field Timecard communicates with your employer's backend API to:

- Authenticate via your employer's identity provider (Active Directory SSO)
- Pull work orders and dispatch assignments
- Push field-reported times, signatures, and status updates

All communication uses HTTPS. No data is sent to any server other than your employer's systems.

## No Third-Party Analytics

Field Timecard does not integrate with any third-party analytics, advertising, or tracking services.

## Data Deletion

To delete all locally stored data:

- **iOS/Android**: Uninstalling the app removes all associated data from the device

Server-side data is controlled by your employer. Contact your administrator to request removal of records stored in your employer's systems.

## Changes to This Policy

If this privacy policy changes, the updated version will be posted in the app repository and the effective date will be updated.

## Contact

If you have any questions or suggestions regarding this privacy policy, please open an issue on [GitHub](https://github.com/nwlogistics/timecard/issues).
