# Smart Aquarium | IoT-Based Environmental Monitoring and Automation System

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![ESP8266](https://img.shields.io/badge/ESP8266-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Android Studio](https://img.shields.io/badge/Android_Studio-3DDC84?style=for-the-badge&logo=androidstudio&logoColor=white)
![IoT](https://img.shields.io/badge/IoT-Internet_of_Things-0078D4?style=for-the-badge)

## Overview

Smart Aquarium is an Internet of Things (IoT)-based environmental monitoring and automation system designed to simplify aquarium management through real-time sensor monitoring, cloud-based data integration and remote mobile interaction.

The project combines environmental sensors, automated hardware components and an ESP8266 NodeMCU microcontroller with a native Android mobile application developed using Java.

The proposed system collects environmental measurements through connected sensors and uses Firebase Realtime Database to store and communicate information between the embedded hardware and mobile application.

Through this architecture, the project aims to provide aquarium owners with a convenient approach to monitoring environmental conditions, managing connected equipment and reducing dependence on continuous manual supervision.

Developed as part of the BSc (Hons) Software Engineering programme at the University of Plymouth, Smart Aquarium demonstrates the practical application of embedded systems, mobile application development, cloud computing, wireless communication and IoT automation within a real-world environmental monitoring scenario.

## Key Features

### Environmental Monitoring

- Aquarium temperature sensor integration.
- Environmental light detection and monitoring.
- Ultrasonic distance measurement.
- Environmental sensor data acquisition.
- Firebase-based sensor data storage.
- Remote environmental monitoring architecture.

### IoT and Embedded Systems

- ESP8266 NodeMCU microcontroller integration.
- C++-based embedded firmware.
- Wireless network communication.
- Environmental sensor integration.
- Sensor-to-cloud communication.
- Automatic lighting control logic.
- Hardware and software interoperability.

### Aquarium Automation

The system's hardware design incorporates components intended to support:

- Automatic fish feeding.
- Aquarium aeration through an air pump.
- Automated LED lighting management.
- Fan-based temperature regulation.
- Smart relay-based equipment control.
- Weight-based measurements.
- Reduced dependence on manual aquarium supervision.

### Mobile Application

- Native Android application developed using Java.
- Graphical mobile user interface.
- User registration and login functionality.
- Personalised user accounts.
- Aquarium control panel interface.
- Firebase Authentication integration.
- Cloud-connected application architecture.

### Cloud Integration

- Firebase Realtime Database integration.
- Cloud-based application data storage.
- Firebase user authentication.
- Communication between embedded hardware and mobile software.
- Remote access to stored environmental data as a design objective.

## Technology Stack

| Technology | Purpose |
|---|---|
| Java | Android application logic and interface development |
| C++ | Embedded systems and microcontroller programming |
| Android SDK | Native mobile application development |
| Firebase Realtime Database | Cloud-based data storage and synchronisation |
| Firebase Authentication | User registration and authentication |
| Android Studio | Mobile application development environment |
| Arduino IDE | Embedded firmware development |
| ESP8266 | IoT processing and wireless communication |
| Gradle | Build automation and dependency management |
| AndroidX | Android application libraries |
| Material Design | User interface components |
| Git | Version control |

## Hardware Components

| Component | Purpose |
|---|---|
| ESP8266 NodeMCU | IoT microcontroller and wireless communication |
| Temperature Sensor | Aquarium temperature measurement |
| Light Sensor | Environmental light detection |
| Ultrasonic Sensor | Distance measurement |
| Weight Sensor | Weight-based measurements |
| Automatic Fish Feeder | Automated feeding |
| Air Pump | Aquarium aeration |
| LED Lights | Aquarium illumination |
| Fan Cooler | Temperature regulation |
| Smart Relay Controller | Electrical equipment switching |
| Breadboard | Electronic circuit prototyping |
| Universal AC/DC Power Supply | Hardware power supply |

## System Architecture

Smart Aquarium follows a four-layer IoT architecture that integrates environmental sensors, embedded hardware, cloud infrastructure and a mobile application.

```mermaid
flowchart TD
    A[Environmental Sensors] --> B[ESP8266 NodeMCU]
    B --> C[Firebase Realtime Database]
    C -.-> D[Android Mobile Application]
    E[Firebase Authentication] <--> D
    D -.-> F[Remote Equipment Management]
    F -.-> B
    B --> G[Lighting Control]
    B -.-> H[Automatic Fish Feeder]
    B -.-> I[Air Pump]
    B -.-> J[Cooling Fan]
```

*The diagram represents the conceptual system architecture. Dotted connections indicate proposed or partially verified functionality.*

### Sensor and Hardware Layer

Environmental sensors provide physical measurements from the aquarium environment, while connected equipment supports the design of automated feeding, lighting, cooling and aeration systems.

### Embedded Systems Layer

The ESP8266 NodeMCU microcontroller handles sensor communication, environmental data acquisition, wireless connectivity and selected hardware control operations.

### Cloud Infrastructure Layer

Firebase provides cloud-based database services and user authentication, supporting communication between the embedded hardware and Android application.

### Mobile Application Layer

The Android application provides a graphical interface for user authentication, aquarium monitoring and interaction with the proposed automation system.

## Getting Started

Follow the instructions below to configure the Smart Aquarium project in your local development environment.

### Prerequisites

Ensure the following software and hardware resources are available:

- Android Studio
- Android SDK
- Compatible Java Development Kit (JDK)
- Android Virtual Device (AVD) or physical Android device
- Arduino IDE
- ESP8266 board support package
- Firebase account
- ESP8266 NodeMCU microcontroller
- Compatible environmental sensors
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/himethweerasinghe44-star/smart-aquarium-iot.git
cd smart-aquarium-iot
```

### 2. Configure the Android Application

1. Launch Android Studio.
2. Select Open Project.
3. Navigate to the `Smart Aquarium` directory.
4. Allow Gradle to synchronise the project dependencies.
5. Install any missing Android SDK components.
6. Resolve dependency compatibility issues where necessary.

### 3. Configure Firebase

Create a Firebase project using the Firebase Console and register the Android application using the following application ID.

```text
com.example.smartaquarium
```

Configure the following Firebase services:

- Firebase Realtime Database
- Firebase Authentication
- Appropriate database access permissions
- Application configuration settings

Download the `google-services.json` configuration file and place it within the following directory.

```text
Smart Aquarium/app/google-services.json
```

Ensure that private authentication credentials and network passwords are excluded from publicly accessible source code.

### 4. Configure the Arduino Firmware

Open the following firmware file using Arduino IDE.

```text
Arduino Code/arduino_code.ino
```

Install the required embedded development libraries.

| Library | Purpose |
|---|---|
| ESP8266WiFi | Wireless network connectivity |
| FirebaseArduino | Firebase communication |
| ArduinoJson | JSON data processing |
| OneWire | Sensor communication |
| DallasTemperature | Temperature sensor integration |

Configure the required wireless network and Firebase connection settings.

Resolve any legacy library compatibility and firmware compilation issues before uploading the firmware to the ESP8266 NodeMCU.

### 5. Run the Android Application

1. Launch an Android Virtual Device or connect a physical Android device.
2. Select the target device within Android Studio.
3. Build and run the application.
4. Register or authenticate using a configured user account.
5. Access the application interface.

The Android application can be developed and tested independently using an emulator or physical Android device. Live environmental monitoring requires the corresponding hardware, network connectivity and cloud services.

## Android Application Specifications

| Specification | Details |
|---|---|
| Application Name | Smart Aquarium |
| Application ID | com.example.smartaquarium |
| Application Version | 1.0 |
| Minimum SDK | API 21 |
| Target SDK | API 32 |
| Compile SDK | API 32 |
| Java Compatibility | Java 8 |
| Build System | Gradle |
| Development Environment | Android Studio |

## Project Objectives

- Design and develop an IoT-based aquarium monitoring system.
- Integrate environmental sensors with embedded hardware.
- Develop a native Android application using Java.
- Implement cloud-based data management using Firebase.
- Enable remote access to aquarium environmental information.
- Explore automated feeding, lighting, cooling and aeration.
- Reduce dependence on continuous manual aquarium supervision.
- Establish communication between embedded hardware, cloud services and mobile applications.
- Apply software engineering principles to a practical environmental monitoring scenario.

## Engineering Concepts Demonstrated

- Internet of Things (IoT).
- Embedded systems programming.
- Native Android application development.
- Object-oriented programming (OOP).
- Cloud computing.
- NoSQL database integration.
- Sensor data acquisition.
- Hardware-software integration.
- Wireless communication.
- Environmental monitoring.
- Automation system design.
- User authentication.
- Mobile user interface development.
- Software development lifecycle.

## Potential Future Enhancements

### Artificial Intelligence and Machine Learning

- Machine learning-based environmental anomaly detection.
- Predictive water quality analysis.
- Computer vision-based fish behaviour monitoring.
- Intelligent feeding recommendations.
- Time-series forecasting of environmental conditions.

### Environmental Monitoring

- Water pH monitoring.
- Dissolved oxygen monitoring.
- Water quality and turbidity measurement.
- Historical sensor data visualisation.
- Real-time environmental alerts.

### Intelligent Automation

- Configurable automatic feeding schedules.
- Adaptive lighting control.
- Intelligent temperature regulation.
- Predictive equipment maintenance.
- Multi-aquarium management.

### Software Development

- Cross-platform mobile application support.
- Enhanced cloud security and access controls.
- Push notification integration.
- Automated unit and integration testing.
- Migration to maintained embedded communication libraries.

## Academic Context

| Category | Details |
|---|---|
| Degree | BSc (Hons) Software Engineering |
| University | University of Plymouth |
| Project Type | IoT and Mobile Application Development |
| Domain | Environmental Monitoring and Automation |
| Specialisation | Embedded Systems, IoT and Cloud Computing |
| Programming Languages | Java and C++ |
| Mobile Platform | Android |
| Cloud Platform | Firebase |
| Hardware Platform | ESP8266 NodeMCU |
| Development Environments | Android Studio and Arduino IDE |

## Author

**Himeth Sanjula Weerasinghe**

MSc Artificial Intelligence | BSc (Hons) Software Engineering

Passionate about artificial intelligence, machine learning, computer vision, embedded systems, software engineering and the development of innovative technology solutions.

[![GitHub](https://img.shields.io/badge/GitHub-himethweerasinghe44--star-181717?style=for-the-badge&logo=github)](https://github.com/himethweerasinghe44-star)

## Acknowledgements

Developed as part of the BSc (Hons) Software Engineering programme at the University of Plymouth, applying academic knowledge and practical engineering skills to the integration of Internet of Things technology, embedded hardware, cloud computing and mobile application development.

## Project Status

This repository preserves an academic IoT prototype. The original implementation contains legacy dependencies and firmware components that require further development and validation. Complete end-to-end monitoring and automated equipment operation remain subject to hardware and software testing.

---

**Smart Aquarium — Exploring the integration of IoT, cloud computing and mobile technology for intelligent environmental monitoring and aquarium management.**
