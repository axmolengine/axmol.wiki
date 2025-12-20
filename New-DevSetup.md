# Axmol Engine - Development Setup (Simplified)

## 🚀 Quick Start

1. **Install PowerShell 7**
   - Windows 10+ includes PowerShell 5.x by default, which works. PowerShell 7 is recommended.
   - macOS / Linux: run `setup.ps1` directly.
   - Note: `setup.ps1` can also be executed in **bash mode** on macOS/Linux.

2. **Run the setup script**
   ```pwsh
   ./setup.ps1
   ```
   This will install dependencies and configure environment variables. Restart your terminal after completion.

3. **Create a new project**
   ```pwsh
   axmol new -p dev.axmol.hellocpp -d ./projects -l cpp HelloCpp
   ```
   - `-l` can be `cpp` or `lua`
   - `--portrait` optional, generates a portrait project

4. **Build the project**
   ```pwsh
   axmol build -p win32
   ```
   Replace `-p` with your target platform.

---

## 📦 Common Build Commands

| Platform      | Example Command |
|---------------|-----------------|
| Windows       | `axmol build -p win32` |
| UWP           | `axmol build -p winuwp` |
| Linux         | `axmol build -p linux` |
| macOS x64     | `axmol build -p osx -a x64 -c` |
| macOS arm64   | `axmol build -p osx -a arm64 -c` |
| iOS (device)  | `axmol build -p ios -a arm64 -c` |
| iOS (sim)     | `axmol build -p ios -a x64 -sdk simulator -c` |
| Android APK   | `axmol build -p android -a arm64` |
| Android AAB   | `axmol build -p android -a arm64 -aab` |
| tvOS          | `axmol build -p tvos -a arm64 -c` |
| WASM          | `axmol build -p wasm` |
| WASM64        | `axmol build -p wasm64` |

👉 Note: `axmol build` can be simplified to just `axmol` when using default options.

---

## 🛠️ Optional IDE Integration

Axmol CLI covers all build needs. If you prefer IDEs:

- **Visual Studio (Windows)**: Run `axmol build`, then open `build/ProjectName.sln`
- **Xcode (macOS/iOS/tvOS)**: Run `axmol build -p osx/ios/tvos`, then open the generated `.xcodeproj`
- **Android Studio**: Run `axmol build -p android`, then open `proj.android`

---

## ⚙️ Advanced Configuration / FAQ

- **Execution Policy**  
  ```pwsh
  # (Windows Git Clone users)
  Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned -Force

  # (Windows ZIP users)
  Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy Bypass -Force
  ```
- **CMake**: If manual build is needed, install [CMake 4.2.0+](https://cmake.org/download/).
- **Android SDK/NDK**: `setup.ps1 -p android` installs minimum NDK (r23d).
- **WASM Debugging**: Default emsdk version is `3.1.73`. Use Chrome DevTools for debugging.

---

## 🎯 Summary

Minimal workflow is just three steps:

1. `./setup.ps1`  
2. `axmol new`  
3. `axmol build`  

Everything else is optional or advanced.
