# Project Setup Guide (Expo + AWS Amplify v6)

This guide covers setting up the local development environment for this project on **Windows** and **macOS**. Because this app uses native modules (`expo-dev-client` and AWS Amplify v6), it runs on a custom development build rather than the standard Expo Go app.

---

## 1. Prerequisites (Windows & macOS)

### A. Node.js (v20 LTS or newer)
1. Download and install **Node.js 20 LTS** (or newer) from [nodejs.org](https://nodejs.org).
2. Verify installation in your terminal:
   ```bash
   node -v
   npm -v
   ```

### B. Java Development Kit (JDK 17) & `JAVA_HOME`
Android Gradle builds require **JDK 17**. Download **Microsoft Build of OpenJDK 17** from https://learn.microsoft.com/en-us/java/openjdk/download or **Eclipse Temurin JDK 17** from [adoptium.net](https://adoptium.net).

#### Windows (`JAVA_HOME` Setup)
1. Install the JDK (enable the **"Set JAVA_HOME variable"** option during installation if prompted).
2. To verify or set it manually:
   * Open **Start** > search **Edit the system environment variables** > click **Environment Variables**.
   * Under **System variables**, click **New** (or **Edit** if `JAVA_HOME` exists):
     * **Variable name:** `JAVA_HOME`
     * **Variable value:** "C:\Program Files\Microsoft\jdk-17.0.x-hotspot" or`C:\Program Files\Eclipse Adoptium\jdk-17.x.x-hotspot` *(verify your exact folder path)*
   * Find the `Path` variable under **System variables**, click **Edit**, and add `%JAVA_HOME%\bin`.
3. Restart your terminal and verify:
   ```powershell
   java -version
   echo \$env:JAVA_HOME
   ```

#### macOS (`JAVA_HOME` Setup)
1. Install the `.pkg` installer for macOS (Apple Silicon `aarch64` or Intel `x64`).
2. Add `JAVA_HOME` to your shell profile (`~/.zshrc` for Zsh or `~/.bash_profile` for Bash):
   ```bash
   echo 'export JAVA_HOME=\$(/usr/libexec/java_home -v 17)' >> ~/.zshrc
   source ~/.zshrc
   ```
3. Verify in your terminal:
   ```bash
   java -version
   echo \$JAVA_HOME
   ```

---

## 2. Android Setup (Windows & macOS)
**Note**: Only Android Studio emulator works for Windows.
### A. Install Android Studio 
1. Download and install [Android Studio](https://developer.android.com/studio).

### B. Configure `ANDROID_HOME`

#### Windows
1. Open **Environment Variables** > **User variables** > click **New**:
   * **Variable name:** `ANDROID_HOME`
   * **Variable value:** `C:\Users\<YourUsername>\AppData\Local\Android\Sdk`
2. Edit your user `Path` variable and add:
   * `%ANDROID_HOME%\platform-tools`
   * `%ANDROID_HOME%\emulator`
3. Restart your terminal and run `adb --version` to verify.

#### macOS
1. Add the Android SDK paths to `~/.zshrc`:
   ```bash
   export ANDROID_HOME=\$HOME/Library/Android/sdk
   export PATH=PATH:ANDROID_HOME/emulator
   export PATH=PATH:ANDROID_HOME/platform-tools
   ```
2. Reload your shell (`source ~/.zshrc`) and run `adb --version` to verify.

### C. Device Setup (Emulator or Physical Phone)
* **Emulator:** Open Android Studio > **Device Manager** > create and launch a virtual device.
* **Physical Android Phone:**
  1. Go to **Settings > About phone** and tap **Build number** 7 times to unlock Developer Options.
  2. Go to **Settings > System > Developer options** and enable **USB debugging**.
  3. Connect your phone via a data-capable USB cable, select **File Transfer (MTP)** mode, and tap **Allow** on the USB debugging prompt.
  4. Verify your computer detects it by running `adb devices` (it should show `<serial> device`).

---

## 3. iOS Setup (macOS Only)

1. **Install Xcode:** Install the required version of Xcode from the Mac App Store or [Apple Developer Downloads](https://apple.com). *(Note: Match your Xcode version to your project's Expo SDK—e.g., Xcode 26 for Expo SDK 52, or Xcode 27 for Expo SDK 58.)*
2. **Initialize Xcode:** Open Xcode once to accept the license agreement and install required components.
3. **Install Simulator Runtime:** Open Xcode **Settings (`Cmd + ,`) > Platforms** and download an iOS Simulator runtime.
4. **Verify Command Line Tools:** In Xcode **Settings > Locations**, confirm **Command Line Tools** is selected (or run `sudo xcode-select -s /Applications/Xcode.app/Contents/Developer`).
5. **Install CocoaPods:**
   ```bash
   brew install cocoapods
   pod --version
   ```

---

## 4. Project Installation & Configuration

1. **Clone the test branch:**
 Create a clean workspace folder: Windows: mkdir C:\dev && cd C:\dev | macOS: mkdir -p ~/dev &&
cd ~/dev
   ```bash
   git clone -b test --single-branch <repository-url>
   cd <project-folder>   
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```


---

## 5. Building & Running the App

### First-Time Native Build (Required Initially & After Adding Native Packages)
Compile the native `expo-dev-client` binary and install it on your connected device or simulator:

* **Android (Windows & macOS):**
  ```bash
  npx expo run:android
  ```
* **iOS (macOS only):**
  ```bash
  npx expo run:ios
  ```

### Daily Development Workflow
Once the development client build is installed on your device/emulator, you do **not** need to run `run:android` or `run:ios` every time:

1. Start the Metro bundler:
   ```bash
   npx expo start --dev-client
   ```
2. Press **`a`** to open on Android or **`i`** to open on iOS Simulator.

---

## 6. Troubleshooting

* **Environment Check:** Run `npx expo-doctor` to detect mismatched dependencies or missing SDK variables.
* **Clean Android Gradle Cache:**
  ```bash
  cd android && ./gradlew clean && cd ..   # macOS
  cd android && gradlew clean && cd ..     # Windows
  ```
* **Clean iOS Pods (macOS):**
  ```bash
  cd ios && pod install --repo-update && cd ..
  ```
