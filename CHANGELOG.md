# Changelog

All notable changes to InventoryPro will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2024-06-06

### Added
- Complete inventory management system with SQLite database
- User authentication (login/register) functionality
- Real-time SMS notifications for low stock alerts
- Product search capabilities by ID and name
- CRUD operations for inventory items (Add, Update, Delete)
- Material Design UI with clean, intuitive interface
- Offline support with local data persistence
- SMS permission handling for notification system
- Grid view display of inventory items
- Professional documentation and setup guides

### Features
- **Authentication System**: Secure user login and registration
- **Inventory Management**: Complete CRUD operations for products
- **SMS Notifications**: Automated alerts when stock runs low
- **Search Functionality**: Quick product lookup capabilities
- **Offline Support**: Full functionality without internet
- **Material Design**: Modern Android UI components

### Technical Details
- Target SDK: API 33 (Android 13)
- Minimum SDK: API 21 (Android 5.0)
- Database: SQLite with custom DBHelper
- Architecture: MVC pattern with Activity-based navigation
- Permissions: SMS sending for notifications
