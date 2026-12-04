# Gravity POS Companion App

**Mobile companion for the Gravity POS desktop system.**

The companion application extends the Windows POS workflow to mobile devices. It provides a local-network inventory mode for staff and an owner-facing reporting mode for monitoring store activity away from the counter.

The mobile app is maintained inside the Gravity POS repository under companion_app/.

## Operating modes

### Inventory Manager

Designed for staff working on the shop floor.

- Pair a mobile device with the desktop POS by scanning a QR code
- Connect over the local Wi-Fi network
- Use the USB connection bridge with ADB port forwarding where configured
- Add products and maintain product details
- Scan barcodes during product entry
- Adjust stock with a recorded adjustment reason
- Reflect supported changes in the desktop application through the local API bridge

### Owner Dashboard

Designed for owners who need a quick view of store performance.

- View sales and transaction summaries
- Monitor customer credit information
- Review low-stock and overdue-credit alerts
- Refresh available data from the desktop system
- Receive scheduled business summaries through Firebase Cloud Messaging when configured

## How it connects to the desktop POS

    Gravity POS (Windows)
          |
          +---- Local companion API
          |        |
          |        +---- Wi-Fi connection
          |        +---- USB / ADB forwarding
          |        +---- QR-based device pairing
          |
          +---- Business summary notifications
                   |
                   v
             Firebase Cloud Messaging
                   |
                   v
             Companion App

The local inventory workflow is intended for devices connected to the same store network or configured USB bridge. Remote notifications use Firebase services and require the relevant project configuration.

## Technology stack

- Flutter and Dart
- Provider for application state
- HTTP client for communication with the desktop service
- mobile_scanner for QR and barcode scanning
- qr_flutter for pairing codes
- Firebase Core and Firebase Cloud Messaging
- flutter_local_notifications for local notifications
- PDF and printing packages for supported report/export workflows

## Project structure

    lib/
      Application and presentation code
      Feature screens and reusable widgets
      Services for local connectivity and notifications
    android/
    ios/
    linux/
    macos/
    web/
    windows/

The platform folders reflect Flutter platform targets. Actual device capabilities depend on the configured platform build and required native services.

## Requirements

- Flutter SDK compatible with the Dart SDK constraint in pubspec.yaml
- Android Studio or the relevant platform toolchain
- A running Gravity POS desktop installation for local inventory pairing
- Firebase project configuration for push notifications

## Run locally

From the companion_app directory:

    flutter pub get
    flutter run

For Android, connect a device or start an emulator before running the command. Platform-specific setup may be required for Firebase, notification permissions and USB debugging.

## Desktop configuration

The Windows POS application exposes companion connectivity settings. Depending on the installed version, these settings include:

- Enabling the local companion server
- Displaying a QR code for pairing
- Configuring paired-session duration
- Enabling scheduled reporting and selecting a closing time

The desktop and mobile applications must use compatible versions of the local API contract.

## Related documentation

- [Gravity POS main project](../README.md)
- [Connectivity Guide](../Connectivity_Guide.md)
- [Production Support Guide](../PRODUCTION_SUPPORT_GUIDE.md)

## Project

Developed by **Hussnain Muhammad** as the mobile companion to Gravity POS.

**Proprietary project.** Repository visibility does not grant permission to reuse, redistribute or commercially deploy the software.
