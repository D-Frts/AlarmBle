# AlarmBle

**Motorcycle Alarm Controller over Bluetooth Low Energy (BLE)**

AlarmBle is an experimental cross-platform mobile application developed with .NET MAUI and C# to remotely control a motorcycle alarm system through Bluetooth Low Energy communication.

The project explores mobile application development, BLE communication, biometric authentication, and the MVVM architectural pattern.

> **Project status:** Incomplete — Development discontinued before the planned functionality was fully implemented.

## Technologies

- **C#** — Main programming language.
- **.NET MAUI** — Cross-platform application framework.
- **XAML** — User interface development.
- **MVVM** — Application architecture.
- **Plugin.BLE** — Bluetooth Low Energy communication.
- **CommunityToolkit.Maui** — MAUI utilities and behaviors.
- **CommunityToolkit.Mvvm** — MVVM implementation.
- **Plugin.Fingerprint** — Biometric authentication.
- **Dependency Injection** — Service and ViewModel management.

## Implemented Features

The following functionality was developed during the project:

### Bluetooth Communication
- BLE device discovery and scanning.
- Device listing and selection.
- Connection and pairing handling.
- GATT service and characteristic discovery.
- Characteristic reading and writing.
- BLE notification handling.

### Alarm Control
- Motorcycle alarm activation and deactivation.
- Independent siren control.
- Independent indicator light control.
- Reading and monitoring alarm component states.

### User Interface
- Main alarm control interface.
- Bluetooth device scanner.
- Application settings.
- Alarm settings.
- Passkey configuration interface.
- Light and dark themes.
- Motorcycle animations associated with application interactions.
- Localization resource structure.

### Authentication
- Biometric authentication integration using Plugin.Fingerprint.

## Architecture

The application follows the **Model-View-ViewModel (MVVM)** architectural pattern, separating presentation, application logic, and data representation.

### Project Structure

```text
AlarmBle/
│
├── Converters/
├── Extensions/
├── Model/
│
├── Platforms/
│   ├── Android/
│   ├── iOS/
│   ├── MacCatalyst/
│   └── Windows/
│
├── Properties/
│
├── Resources/
│   ├── AppIcon/
│   ├── Fonts/
│   ├── Images/
│   ├── Localization/
│   ├── Raw/
│   ├── Splash/
│   └── Styles/
│
├── View/
│   ├── MainPage.xaml
│   ├── ScannerPage.xaml
│   ├── SettingsPage.xaml
│   ├── AppSettingsPage.xaml
│   ├── AlarmSettingsPage.xaml
│   └── ChangePasskeyPage.xaml
│
├── ViewModel/
│
├── App.xaml
├── AppShell.xaml
├── MauiProgram.cs
├── AlarmBle.csproj
└── AlarmBle.sln
```

### Main Components

| Component | Responsibility |
|---|---|
| View | XAML pages and user interface |
| ViewModel | Application logic, commands, and observable properties |
| Model | Application and communication data models |
| Converters | Data conversion for UI binding |
| Extensions | Reusable application extensions |
| Platforms | Platform-specific configurations |

### Dependency Injection

The application uses the built-in .NET MAUI dependency injection container to register and provide services and ViewModels.

Bluetooth and biometric functionality are organized into dedicated services, allowing their consumption through dependency injection.

## Bluetooth Communication

Bluetooth communication is implemented using the **Generic Attribute Profile (GATT)** through the Plugin.BLE library.

The application interacts with a compatible BLE peripheral through dedicated characteristics responsible for different alarm functions.

### Alarm Characteristics

| Characteristic | Purpose |
|---|---|
| State | Main alarm activation state |
| Siren | Audible alarm control |
| Blinkers | Visual indicator control |

The application implements characteristic reading, writing, and notification handling to interact with the remote device and synchronize the displayed states.

**Note:** Communication requires a compatible BLE peripheral implementing the GATT service and characteristics expected by the application.

## Development Environment

The project was originally developed using:

- C#
- .NET 7
- .NET MAUI
- Visual Studio
- Android SDK

The project file includes target configurations for:

- Android
- iOS
- Mac Catalyst
- Windows

## Repository

Clone the repository:

```bash
git clone https://github.com/D-Frts/AlarmBle.git

cd AlarmBle
```

Restore the project dependencies:

```bash
dotnet restore AlarmBle.sln
```

## Project Status

AlarmBle was developed as an experimental project to explore the integration of mobile applications with external hardware through Bluetooth Low Energy.

Development was discontinued before all planned functionality and validation were completed.

The repository is preserved as a record of the implementation, architectural decisions, and technologies explored during development.

It should not be considered a finished or production-ready application.

## Related Project

**ESP32-AlarmBLE** — Embedded firmware developed for the ESP32, responsible for BLE communication, motion detection, and motorcycle alarm control.

[View ESP32-AlarmBLE Repository](https://github.com/D-Frts/ESP32-AlarmBLE)

## License

This project is licensed under the MIT License.

See [LICENSE.txt](LICENSE.txt) for details.

## Author

**Danilo**

[GitHub Profile](https://github.com/D-Frts)
