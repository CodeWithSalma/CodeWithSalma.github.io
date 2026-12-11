# Mobile Automation – Sauce Labs My Demo App (Android)

Android testing of [Sauce Labs My Demo App](https://github.com/saucelabs/my-demo-app-android) using Katalon Studio and Appium on a real device.

!!! warning "Status: in progress"
    Execution is recorded for the Login feature only. Cart and Checkout have not been run yet.

---

## Technology Stack

| Technology     | Purpose                      |
| -------------- | ---------------------------- |
| Katalon Studio | Test cases and automation    |
| Appium 3.8.0   | Mobile automation server     |
| UiAutomator2   | Android driver               |
| Groovy         | Test scripts                 |

**Test environment:** Xiaomi Redmi Note 8 Pro, Android 10. Application version 2.3.0.

## Test Design

| Module    | Designed test cases |
| --------- | ------------------- |
| Login     | 18                  |
| Cart      | 18                  |
| Checkout  | 29                  |
| **Total** | **65**              |

37 test cases are marked for automation. Scripts are available for part of the Login, Cart, Checkout and E2E scenarios.

## Current Results

Login: **13 cases executed — 8 passed, 5 failed** (failures under review).

## Project Structure

```text
SauceKatalonAndroid/
├── Test Cases/         # Cart, Checkout, E2E, Login
├── Scripts/            # Groovy scripts
├── Object Repository/  # Mobile objects
├── Data Files/         # Test data
└── androidapp/         # Application under test
```

## How to Run

1. Install Katalon Studio, Appium and the UiAutomator2 driver.
2. Enable USB debugging on an Android device and connect it.
3. Open the project in Katalon Studio.
4. Update the APK path in `Mobile.startApplication(...)`.
5. Run a test case on the device.

## Next Steps

- Review the failed Login cases.
- Execute the Cart and Checkout test cases.
- Complete the remaining automation scripts.

## Repository

[SauceKatalonAndroid](https://github.com/CodeWithSalma/SauceKatalonAndroid)
