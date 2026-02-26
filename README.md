# Android Automotive Car API Demo

## Intro
This project demonstrates how to use the Android Automotive **CAR API** to read and write vehicle properties using the `CarPropertyManager`.  

It includes examples of interacting with both **SYSTEM** properties (such as vehicle speed, gear selection, etc.) and custom **VENDOR** properties.  
The project covers usage of all permission protection levels:
- normal  
- dangerous  
- signature/privileged  

The project supports both **Gradle-based builds** and **AOSP (Android.bp)** builds.

---

## CAR API Usage Overview

To work with the Car API, the following steps are implemented in the project:

### 1. Add `android.car` library  
Included in both the Gradle build file and AOSP `Android.bp`.

### 2. Add required permissions  
All necessary CAR API permissions are added to the AndroidManifest.xml.

### 3. Request runtime permissions  
All `dangerous` permissions are requested inside `onCreate()`.

### 4. Use `CarPropertyManager`  
The main activity demonstrates:
- Registering listeners using `registerCallback()`
- Getting values using `getIntProperty()`, `getFloatProperty()`, etc.
- Setting values using `setBooleanProperty()`, `setIntProperty()`, etc.

---

## Testing the App

You can test this project on any Android Automotive setup, including:

- **Android Automotive Emulator**  
  (Example: `aosp_car_x86-userdebug` build)

- **Any custom AOSP-based Automotive build**  
  Useful for testing **VENDOR** properties.

- **Commercial Automotive Emulators**
  (E.g., emulators that provide vehicle property simulation tools)

### Changing vehicle data  
Use **AVD Extended Controls** to modify vehicle speed, gear position, battery level, etc.

---

## Running the App

Start the application using ADB:

```bash
am start -n com.example.carapi/.MainActivity