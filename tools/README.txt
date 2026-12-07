Put Android platform-tools here (not included in this project):

  adb.exe   (from https://developer.android.com/tools/releases/platform-tools
             - download the "SDK Platform-Tools for Windows" zip and copy adb.exe
               plus its AdbWinApi.dll / AdbWinUsbApi.dll into this folder)

Used by:
  - transport usb (adb reverse tcp:9000 tcp:9000)   see docs/ARCHITECTURE.md section 4.2
  - tools/check_env.py (created in task M0-3) verifies: python version, bleak import,
    adb presence, device authorization state, WiFi reachability.
