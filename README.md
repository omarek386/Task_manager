<div align="center">

<!-- Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:21384A,55:396685,100:79ADAD&height=220&section=header&text=Task%20Manager&fontSize=52&fontColor=FFFFFF&fontAlignY=38&desc=Android%20Jetpack%20Compose%20Task%20Completion%20UI&descSize=18&descAlignY=58&descColor=E2F1F1" alt="Task Manager Header Banner" width="100%" />

<br />

<!-- Tech Stack Badges -->
<p>
  <img src="https://img.shields.io/badge/Kotlin-2.0.21-396685?style=for-the-badge&logo=kotlin&logoColor=79ADAD&labelColor=21384A" alt="Kotlin 2.0.21" />
  <img src="https://img.shields.io/badge/Jetpack_Compose-BOM_2024.09.00-396685?style=for-the-badge&logo=jetpackcompose&logoColor=79ADAD&labelColor=21384A" alt="Jetpack Compose BOM 2024.09.00" />
  <img src="https://img.shields.io/badge/Material_3-Compose-396685?style=for-the-badge&logo=materialdesign&logoColor=79ADAD&labelColor=21384A" alt="Material 3" />
  <img src="https://img.shields.io/badge/Android-API_24--36-396685?style=for-the-badge&logo=android&logoColor=79ADAD&labelColor=21384A" alt="Android API 24-36" />
  <img src="https://img.shields.io/badge/Gradle-8.13_Kotlin_DSL-396685?style=for-the-badge&logo=gradle&logoColor=79ADAD&labelColor=21384A" alt="Gradle 8.13 Kotlin DSL" />
  <img src="https://img.shields.io/badge/AGP-8.13.0-396685?style=for-the-badge&logo=androidstudio&logoColor=79ADAD&labelColor=21384A" alt="Android Gradle Plugin 8.13.0" />
</p>

<p>
  <a href="#overview">Overview</a> •
  <a href="#features">Features</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#project-structure">Project Structure</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#author">Author</a>
</p>

</div>

---

## Overview

**Task Manager** is a native Android application built with **Kotlin** and **Jetpack Compose (Material 3)**. It implements a focused, single-screen **Task Completed** confirmation UI inside a Material 3 `Scaffold`, demonstrating Compose layout composition (`Column`, `Image`, `Text`), edge-to-edge rendering, design-time `@Preview` tooling, and adaptive Material 3 theming with Android 12+ dynamic color support.

---

## Features

Strictly reflecting what the repository currently implements:

- **Task Completed Confirmation Screen (`MainActivity.kt`)**
  - Renders a centered vertical `Column` (`fillMaxSize()`, `Arrangement.Center`, `Alignment.CenterHorizontally`) via the `Greeting` composable.
  - Displays the `ic_task_completed` checkmark drawable (`app/src/main/res/drawable-nodpi/ic_task_completed.png`).
  - Displays a bold `"All tasks completed"` heading (`top = 24.dp`, `bottom = 8.dp`) paired with a `"Nice work!"` subtitle (`16.sp`).
- **Edge-to-Edge Rendering**
  - Enables edge-to-edge display in `MainActivity.onCreate` via `enableEdgeToEdge()` and hosts content inside a Material 3 `Scaffold`.
- **Material 3 Theming & Dynamic Color (`ui/theme/`)**
  - `TaskManagerTheme` detects the system dark/light theme via `isSystemInDarkTheme()`.
  - Enables Material You dynamic colors (`dynamicDarkColorScheme` / `dynamicLightColorScheme`) on Android 12+ (`API 31+`), falling back to custom `DarkColorScheme` and `LightColorScheme` definitions in `Color.kt` and `Theme.kt`.
  - Defines base Material 3 typography in `Type.kt`.
- **Compose Design-Time Preview**
  - Provides `GreetingPreview` (`@Preview(showBackground = true)`) for previewing the UI directly in Android Studio.
- **Gradle Version Catalog & Starter Test Setup**
  - Centralizes dependency and plugin versions in `gradle/libs.versions.toml`.
  - Includes starter local JUnit 4 (`ExampleUnitTest.kt`) and AndroidX instrumented (`ExampleInstrumentedTest.kt`) test scaffolding.

---

## Tech Stack

| Category | Technology | Version / Configuration |
| :--- | :--- | :--- |
| **Language** | Kotlin | `2.0.21` (JVM Target `11`) |
| **UI Toolkit** | Jetpack Compose | Compose BOM `2024.09.00` + Compose Compiler Plugin |
| **Design System** | Material 3 | `androidx.compose.material3` |
| **Android SDK** | Android | `minSdk 24` (Android 7.0) · `compileSdk 36` · `targetSdk 36` |
| **Core Libraries** | AndroidX Core / Lifecycle / Activity Compose | `core-ktx 1.17.0` · `lifecycle-runtime-ktx 2.9.4` · `activity-compose 1.11.0` |
| **Build System** | Gradle (Kotlin DSL) & AGP | Gradle `8.13` · AGP `8.13.0` · Version Catalog |
| **Testing** | JUnit 4, AndroidX Test, Espresso, Compose UI Test | `junit 4.13.2` · `androidx.test.ext:junit 1.3.0` · `espresso-core 3.7.0` |

---

## Project Structure

```text
Task_manager/
├── app/
│   ├── build.gradle.kts                                   # App module config (SDK 24–36, Compose, dependencies)
│   ├── proguard-rules.pro                                 # ProGuard rules
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml                        # App manifest & MainActivity launcher entry
│       │   ├── java/com/example/taskmanager/
│       │   │   ├── MainActivity.kt                        # Activity, Greeting composable & GreetingPreview
│       │   │   └── ui/theme/
│       │   │       ├── Color.kt                           # Material 3 color tokens
│       │   │       ├── Theme.kt                           # TaskManagerTheme (dark/light & dynamic color)
│       │   │       └── Type.kt                            # Material 3 Typography definitions
│       │   └── res/
│       │       ├── drawable/                              # Adaptive launcher background & foreground vectors
│       │       ├── drawable-nodpi/
│       │       │   └── ic_task_completed.png              # Task completed checkmark graphic
│       │       ├── mipmap-*/                              # Launcher icons across screen densities
│       │       ├── values/                                # strings.xml, colors.xml, themes.xml
│       │       └── xml/                                   # backup_rules.xml, data_extraction_rules.xml
│       ├── test/java/com/example/taskmanager/
│       │   └── ExampleUnitTest.kt                         # Starter local JUnit 4 test
│       └── androidTest/java/com/example/taskmanager/
│           └── ExampleInstrumentedTest.kt                 # Starter AndroidX instrumented test
├── gradle/
│   ├── libs.versions.toml                                 # Centralized Gradle Version Catalog
│   └── wrapper/
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties                      # Gradle 8.13 wrapper configuration
├── build.gradle.kts                                       # Top-level plugin declarations
├── gradle.properties                                      # Project-wide Gradle & Kotlin settings
├── settings.gradle.kts                                    # Root project name ("Task manager") & :app include
├── gradlew                                                # Gradle wrapper script (Unix)
└── gradlew.bat                                            # Gradle wrapper script (Windows)
```

---

## Getting Started

### Prerequisites

- **Android Studio** compatible with **Android Gradle Plugin `8.13.0`**
- **JDK 17+** (required to run Gradle `8.13` / AGP `8.13.0`; the project compiles to Java `11` bytecode)
- **Android SDK Platform 36** (`compileSdk = 36`, `targetSdk = 36`)
- An **Android emulator or physical device** running **Android 7.0 (API 24)** or higher

### 1. Clone the Repository

```bash
git clone https://github.com/omarek386/Task_manager.git
cd Task_manager
```

### 2. Open & Run in Android Studio

1. Open **Android Studio**, choose **File → Open**, and select the `Task_manager` directory.
2. Allow **Gradle Sync** to resolve dependencies from `gradle/libs.versions.toml`.
3. Choose an emulator or connected Android device (API 24+) and run the `app` configuration.
4. *(Optional)* Open `app/src/main/java/com/example/taskmanager/MainActivity.kt` in **Split** or **Design** view to inspect `GreetingPreview`.

### 3. Build & Test via Command Line

On **macOS / Linux** (make the wrapper executable on first run if needed):

```bash
chmod +x gradlew
./gradlew assembleDebug
```

On **Windows**:

```powershell
gradlew.bat assembleDebug
```

Additional Gradle tasks:

```bash
# Install the debug APK on a connected device or running emulator
./gradlew installDebug

# Run local unit tests
./gradlew testDebugUnitTest

# Run instrumented tests on a connected Android device or emulator
./gradlew connectedDebugAndroidTest
```

---

## Author

<div align="center">

### **Omar Khalifa**
**Mobile & Full-Stack Developer** · Alexandria, Egypt

<p>
  <a href="https://omarkhalifa.me">
    <img src="https://img.shields.io/badge/Portfolio-omarkhalifa.me-396685?style=for-the-badge&labelColor=21384A" alt="Portfolio - omarkhalifa.me" />
  </a>
  <a href="https://linkedin.omarkhalifa.me">
    <img src="https://img.shields.io/badge/LinkedIn-Omar_Khalifa-396685?style=for-the-badge&labelColor=21384A" alt="LinkedIn - Omar Khalifa" />
  </a>
  <a href="mailto:omar@omarkhalifa.me">
    <img src="https://img.shields.io/badge/Email-omar%40omarkhalifa.me-396685?style=for-the-badge&labelColor=21384A" alt="Email - omar@omarkhalifa.me" />
  </a>
</p>

</div>

<!-- Footer Banner -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:21384A,55:396685,100:79ADAD&height=110&section=footer" alt="Task Manager Footer Banner" width="100%" />
</div>
