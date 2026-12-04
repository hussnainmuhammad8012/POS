# Gravity POS

**Offline-first desktop point-of-sale and inventory management for independent retail businesses.**

Gravity POS is a Windows-focused desktop application built with Flutter and SQLite. It brings checkout, product and stock management, customer accounts, supplier records and business reporting into one locally operated system. Its offline-first design keeps core store operations available without depending on a continuously available cloud connection.

The repository also contains a Flutter companion application and integrates with the separate RaiRoyals client-management and license service for client activation, device authorization and software update delivery.

## Product capabilities

### Point of sale
- Product lookup and barcode scanning
- Cart and checkout workflows
- Retail and wholesale pricing
- Cash, card and credit sale methods
- Transaction records and receipt generation
- Customer-linked credit tracking

### Inventory and catalogue
- Product and category management
- Product variants and units of measure
- Stock movement tracking for incoming, outgoing and adjustment activity
- Low-stock visibility
- Supplier and purchasing-related records

### Customers and accounts
- Customer profiles and transaction history
- Credit ledger and payment collection
- Outstanding balance visibility
- Contact information for customer follow-up

### Reporting and analytics
- Revenue, cost and profit summaries
- Sales trends and category performance
- Top-selling products and categories
- Date-range reporting
- PDF report generation

### Desktop experience and operations
- Adaptive desktop interface
- Light, dark and Star Admin themes
- Store branding settings
- Local SQLite persistence
- Database backup and restore support
- Windows packaging and installer configuration

Feature availability and calculations are defined by the implementation and the accompanying business-logic documentation.

## Connected client-management ecosystem

Gravity POS uses a separate RaiRoyals client-management system to support software licensing and client operations. The POS application and the RaiRoyals portals are maintained in separate repositories.

    Gravity POS (Windows desktop)
           |
           | License key + device ID + app version
           v
    RaiRoyals Backend (Express API)
           |
           +---- MongoDB client and license records
           +---- Device binding and trial/access status
           +---- Software update availability and delivery
           +---- Feedback submission and attachments
           ^
           |
    RaiRoyals Management Portal (React)
           +---- Admin login and dashboard
           +---- Client and license management
           +---- Feedback management
           +---- Software update management

During activation, the desktop client sends its license key, generated device identifier, application version and platform to the RaiRoyals /api/verify-license endpoint. The service checks the license, associates it with a device, returns the client's access/trial state and can provide update information when requested. The management portal gives the administrator an interface for maintaining client records, controlling access, reviewing feedback and publishing targeted or general software updates.

Related repositories:
- [RaiRoyals Management Portal - Frontend](https://github.com/hussnainmuhammad8012/RaiRoyalsCode_frontend)
- [RaiRoyals Management Portal - Backend](https://github.com/hussnainmuhammad8012/RaiRoyalsCode_Backend)

## Companion mobile application

The companion_app/ directory contains a Flutter mobile application designed to extend the desktop workflow.

- QR-based pairing with the desktop application
- Local-network inventory management and stock adjustments
- Wi-Fi connectivity and USB/ADB bridge support
- Owner-facing sales and credit summaries
- Notifications and scheduled business summaries through Firebase Cloud Messaging

See the [Companion App guide](companion_app/README.md) for its modes and setup details.

## Technology stack

| Area | Technology |
|---|---|
| Desktop application | Flutter, Dart |
| Local database | SQLite |
| Data access | sqflite, sqflite_common_ffi |
| State management | Provider |
| Charts | fl_chart |
| Reports and printing | pdf, printing |
| Barcode support | barcode, barcode_widget |
| Desktop integration | bitsdojo_window, tray_manager |
| Companion mobile app | Flutter, Provider |
| Push notifications | Firebase Cloud Messaging |
| Client licensing service | Express 5, Node.js, MongoDB, Mongoose, JWT |
| Management portal | React 18, Vite, React Router, Axios |

## Architecture

The desktop application is organized around a layered structure:

1. **Presentation:** Flutter screens, reusable widgets and interaction components.
2. **Application:** Providers and application services coordinate user actions and business workflows.
3. **Domain and models:** Business entities and application-level data structures.
4. **Data:** Repository/database access and SQLite persistence.
5. **Integration:** Barcode, printing, PDF, desktop platform and RaiRoyals licensing services.

The SQLite database is the local source of operational data for the desktop application. Versioned database migrations support schema evolution while retaining existing store records.

## Getting started

### Requirements
- Windows 10/11 development environment
- Flutter SDK compatible with the Dart SDK constraint in pubspec.yaml
- Visual Studio with the Windows desktop C++ workload
- Git

### Run the desktop application

    flutter doctor
    flutter config --enable-windows-desktop
    flutter pub get
    flutter run -d windows

### Build a Windows release

    flutter build windows --release

The repository includes Windows installer configuration in installer_script.iss. Review the installer paths and application version before producing a distributable package.

### Companion app

The companion application is a separate Flutter package under companion_app/.

    cd companion_app
    flutter pub get
    flutter run

Platform-specific Firebase configuration and mobile signing credentials must be supplied locally and must not be committed to the repository.

## Business logic and operations documentation

- [Business Logic & Report Calculations](business_logic_reports.md)
- [Production Support & Data Reliability Guide](PRODUCTION_SUPPORT_GUIDE.md)
- [Connectivity Guide](Connectivity_Guide.md)
- [Units of Measure Guidelines](UOM_Guideline.md)
- [Companion App Guide](companion_app/README.md)

## Verification

The project owner reports that the POS application has completed its functional testing and is considered complete. The repository includes a Flutter test directory and supporting operational documentation. Test results should be described in a CV or technical discussion according to the actual test activities performed, rather than inferred from the presence of test files.

## Project

Developed by **Hussnain Muhammad**.

**Proprietary project.** The repository is published for portfolio and review purposes. Do not assume that public visibility grants permission to reuse, redistribute or commercially deploy the software.
