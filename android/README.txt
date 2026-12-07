This folder will hold the Android Studio project, created by task M0-2.

Do NOT create any files here before M0. The project will be generated with
these parameters (see docs/ARCHITECTURE.md section 2.2):

  name:             CommLink
  package:          com.grouplab.commlink
  language:         Kotlin
  minSdk:           26 (Android 8.0)
  targetSdk:        34
  build:            Gradle Kotlin DSL, single :app module, classic Views (no Compose)

Required permissions (declared in M0-2, used in M2/M3/M4):
  INTERNET, ACCESS_NETWORK_STATE,
  BLUETOOTH_SCAN, BLUETOOTH_ADVERTISE, BLUETOOTH_CONNECT (Android 12+),
  ACCESS_FINE_LOCATION (Android 8-11 BLE scan)
