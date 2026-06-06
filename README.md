# InventoryPro
> Modern Android inventory management system with real-time SMS notifications

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Android](https://img.shields.io/badge/platform-Android-green.svg)
![API](https://img.shields.io/badge/API-21%2B-brightgreen.svg)

## Overview

InventoryPro is a comprehensive Android application designed for small to medium businesses to efficiently manage their product inventory. The app provides real-time inventory tracking, low stock alerts via SMS notifications, and a user-friendly interface for managing products, quantities, and stock levels.

## Key Features

• **User Authentication** - Secure login and registration system with SQLite backend
• **Inventory Management** - Add, update, delete, and search products with real-time data
• **SMS Notifications** - Automated low stock alerts sent directly to management
• **Product Search** - Quick product lookup by ID or name
• **Offline Support** - Full functionality without internet connectivity
• **Data Persistence** - Reliable SQLite database for local data storage
• **Material Design UI** - Clean, intuitive interface following Android design guidelines

## Tech Stack

- **Framework**: Android SDK (API 21+)
- **Language**: Java
- **Database**: SQLite with custom DBHelper
- **UI Components**: Material Design Components, ConstraintLayout
- **Build System**: Gradle
- **Permissions**: SMS sending capabilities
- **Architecture**: MVC pattern with Activity-based navigation

## Installation & Setup

### Prerequisites
- Android Studio Arctic Fox (2020.3.1) or later
- Android SDK API 21 or higher
- Device/Emulator with SMS capability for full functionality

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/fawcetteugenea/inventrypro.git
   cd inventrypro
   ```

2. **Open in Android Studio**
   - Launch Android Studio
   - Select "Open an existing project"
   - Navigate to the cloned directory

3. **Build the project**
   ```bash
   ./gradlew build
   ```

4. **Run the application**
   - Connect an Android device or start an emulator
   - Click "Run" in Android Studio or use:
   ```bash
   ./gradlew installDebug
   ```

### Configuration

The app requires SMS permissions for stock alerts. Ensure your device/emulator supports SMS functionality or use a physical device for full feature access.

## Usage

### Getting Started
1. **Registration**: Create a new account on first launch
2. **Login**: Access your inventory dashboard
3. **Add Products**: Use the dashboard to add new inventory items
4. **Manage Stock**: Update quantities, search products, or remove items
5. **Monitor Alerts**: Receive SMS notifications when stock runs low

### Code Example - Adding Items Programmatically
```java
DBHelper dbHelper = new DBHelper(context);
boolean success = dbHelper.addItem("Product Name", 50);
if (success) {
    Toast.makeText(context, "Item added successfully", Toast.LENGTH_SHORT).show();
}
```

## Project Structure

```
app/src/main/
├── java/com/example/inventoryapp/
│   ├── MainActivity.java          # Authentication entry point
│   ├── DashboardActivity.java     # Main inventory management
│   ├── LoginActivity.java         # User login functionality
│   ├── RegisterActivity.java      # User registration
│   ├── DBHelper.java              # SQLite database operations
│   └── InventoryAppMain.java      # Core inventory logic
├── res/
│   ├── layout/                    # UI layout files
│   ├── values/                    # App resources and strings
│   └── mipmap/                    # App icons
└── AndroidManifest.xml            # App configuration and permissions
```

## Contributing

We welcome contributions to improve InventoryPro! Please follow these guidelines:

### Development Process
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-feature`)
3. Commit your changes (`git commit -am 'Add new feature'`)
4. Push to the branch (`git push origin feature/new-feature`)
5. Create a Pull Request

### Coding Standards
- Follow standard Java naming conventions
- Add comments for complex logic
- Test on multiple API levels (21+)
- Ensure SMS functionality doesn't break on devices without telephony

### Bug Reports
Please include:
- Android version and device model
- Steps to reproduce the issue
- Expected vs actual behavior
- Screenshots if applicable

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contact & Support

For questions, support, or collaboration opportunities:

- **WhatsApp**: +254794689731
- **LinkedIn**: [https://www.linkedin.com/in/fawcetteugene/](https://www.linkedin.com/in/fawcetteugene/)

## Acknowledgments

- Android Material Design Components for UI elements
- SQLite for reliable local data storage
- Android SMS Manager for notification capabilities
