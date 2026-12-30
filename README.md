# FragmentExample2

Developed by Dr. Zeeshan Bhatti

## Overview
`FragmentExample2` (package: `com.myweb.fragmentexample2`) is an Android Studio Java classroom example demonstrating dynamic Fragment switching between `FeesFragment`, `ProfileFragment`, and `ResultFragment` using `FragmentManager`.

## Learning Objectives
- Replacing fragments dynamically inside a `FragmentContainerView` using `FragmentManager`.
- Using `setReorderingAllowed(true)` and `addToBackStack()` for proper back-button navigation between fragments.
- Binding button click listeners to switch UI sections inside one `Activity`.

## Technologies Used
- **Language:** Java (Java 11)
- **UI & Layouts:** XML, `ConstraintLayout`, `FragmentContainerView`
- **AndroidX Libraries:** `appcompat`, `activity`, `constraintlayout`, `fragment`
- **Design:** Material Components (`com.google.android.material:material`)
- **Build System:** Gradle 8.13 (Kotlin DSL) with Android Gradle Plugin 8.11.2
- **Testing Dependencies:** JUnit 4, AndroidX JUnit, Espresso

## Project Features
- Switching between `FeesFragment`, `ProfileFragment`, and `ResultFragment` via `btnFees`, `btnProfile`, and `btnResult`.
- Back stack support for returning to previously displayed fragments.

## Project Structure
```text
FragmentExample2/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/myweb/fragmentexample2/
│       │   ├── MainActivity.java
│       │   ├── FeesFragment.java
│       │   ├── ProfileFragment.java
│       │   └── ResultFragment.java
│       └── res/layout/
│           ├── activity_main.xml
│           ├── fragment_fees.xml
│           ├── fragment_profile.xml
│           └── fragment_result.xml
├── gradle/
│   ├── libs.versions.toml
│   └── wrapper/
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── gradlew
└── gradlew.bat
```

## Requirements
- **Android Studio:** Compatible with AGP 8.11.2 (exact version Not specified in project files)
- **JDK:** Java 11 (`sourceCompatibility` / `targetCompatibility` = `JavaVersion.VERSION_11`)
- **Gradle:** 8.13 (configured via Gradle Wrapper)
- **Android SDK:** `minSdk 24`, `compileSdk 36`, `targetSdk 36`

## How to Run
1. Clone or download this repository.
2. Open **Android Studio** and select **Open**.
3. Choose the `FragmentExample2` folder.
4. Wait for Gradle Sync to finish.
5. Select an emulator or Android device (API 24+) and click **Run**.

## Educational Purpose
This project is an educational example for teaching Android Fragments and transaction back stacks.

## Author
Dr. Zeeshan Bhatti

GitHub:
https://github.com/DrZeeshanBhatti
