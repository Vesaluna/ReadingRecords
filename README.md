**Language / 语言:** **English** · [简体中文](docs/README.zh-CN.md) · [Italiano](docs/README.it.md) · [日本語](docs/README.ja.md) · [한국어](docs/README.ko.md)

# Reading Records — Project Documentation

This project is a digital reading management tool developed for the iOS platform, designed to provide users with an efficient and private solution for tracking reading progress and managing data. The system is built using Apple's SwiftUI framework and SwiftData persistence engine, following the MVVM architectural pattern.

### 1. Project Overview
* **Development Date**: April 18, 2026 – April 25, 2026
* **Core Objective**: To solve the issues of difficulty in quantifying progress and the risk of data loss during multi-book reading sessions.

### 2. Tech Stack & Requirements

#### 2.1 Technical Specifications
* **Language**: Swift 5.10
* **UI Framework**: SwiftUI
* **Persistence Layer**: SwiftData (The evolution of Core Data)
* **Export Format**: JSON (JavaScript Object Notation)
* **Communication**: MessageUI (For the email feedback system)

#### 2.2 Runtime Environment
* **IDE**: Xcode 17.0 or higher
* **OS**: iOS 17.0 or higher
* **Hardware**: iPhone 15 Pro or above (Simulator or Physical Device)

### 3. Functional Modules

#### 3.1 Book & Progress Management
* **Structured Storage**: Stores book metadata including title, author, publisher, and ISBN-related information.
* **Atomic Logging**: Every piece of reading progress is recorded as an independent `ReadingLog` object. The system calculates current page numbers and percentage progress in real-time via aggregation algorithms.
* **Cascade Handling**: Utilizes `@Relationship(deleteRule: .cascade)` to ensure that associated reading logs are automatically destroyed when a book is deleted, maintaining database referential integrity.

#### 3.2 Data Portability (Backup & Recovery)
* **Export Logic**: Serializes the full `[Book]` object graph into a JSON string, supporting cross-device sharing via `UIActivityViewController`.
* **Import Logic**: Supports `.fileImporter` for system-level file selection, integrating Security-Scoped Resources management to achieve full data restoration.

#### 3.3 Internationalization (i18n)
* **Dynamic Switching**: An in-app language switching logic independent of system settings, supporting **Simplified Chinese**, **English**, **Italiano**, **Japanese**, and **Korean**.
* **Resource Management**: High-precision string matching implemented via String Catalogs (`.xcstrings`).

### 4. Project Directory Structure

```text
./
├── 阅读记录/                 # Main App Directory
│   ├── ____App.swift       # App Entry Point
│   ├── Models/             # Core Data Models (Book, ReadingInsights)
│   ├── Views/              # UI Presentation Layer
│   │   ├── ContentView.swift & MainTabView.swift
│   │   ├── Book/           # Book lists, detail editing, and progress components
│   │   ├── History/        # Reading history review and tag management
│   │   ├── Profile/        # User settings, data management, and feedback system
│   │   └── Statistics/     # Statistics charts, badges, and timeline
│   ├── Managers/           # Business Logic Layer (DataManager, LanguageManager)
│   ├── Resources/          # Localization Strings (Localizable.xcstrings)
│   └── Assets.xcassets/    # Static Assets (Icons, Colors)
└── 阅读记录.xcodeproj        # Xcode Project File
```

### 5. Installation & Usage Guide
1. **Clone the Repository**:
   ```bash
   git clone https://github.com/Vesaluna/ReadingRecords.git
   ```
2. **Launch Project**: Double-click the `阅读记录.xcodeproj` file in the root directory.
3. **Configure Environment**: Select a suitable iOS 17+ simulator (iPhone 15 Pro recommended) from the Xcode toolbar.
4. **Build & Run**: Press `Command + R` to launch the application.

### 6. Development Standards Summary
* **Performance Optimization**: Implements efficient, responsive database retrieval using the `@Query` property wrapper.
* **Security**: Enforces strict type validation and exception handling (`do-catch` mechanisms) during the import process to prevent application crashes caused by corrupted JSON files.
* **Interaction Standards**: Integrates `UIImpactFeedbackGenerator` for haptic feedback on key operations to enhance user perceptibility.

### 7. References & Acknowledgments

#### 7.1 Technical Documentation & Language Standards
* **[Swift Documentation (Chinese Edition)](https://swift.readthedocs.io/zh-cn/latest/)**: The primary reference for core logic, syntax standards, and engineering architecture.
* **[Apple Developer Documentation](https://developer.apple.com/documentation/)**: In-depth resource for SwiftUI framework, SwiftData persistence, and iOS system APIs.

#### 7.2 AI-Assisted Collaboration
* **[Google Gemini](https://gemini.google.com/)**: As an **AI-Assisted Developer**, Gemini provided critical support in code refactoring, localization (IT/JA/KO), logic debugging, and documentation.
* **[Nano Banana 2 (Gemini 3 Flash Image)](https://gemini.google.com/)**: Assisted in generating original visual assets, UI concept designs, and App icon sketches.

### 8. License & Statements

#### 8.1 Open Source License
* This project is licensed under the **[MIT License](LICENSE)**. You are free to use, copy, modify, and distribute this software, provided that the original copyright and license notice are included.

#### 8.2 Academic Statement
* This project is intended for **academic exchange** and **coursework submission** purposes only.
* The developers are not responsible for any direct or indirect losses incurred from the use of this software.
