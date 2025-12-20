# Axmol Engine - Development Setup (Simplified)

## 🚀 Quick Start

### 1. **Install PowerShell 7**

- **Windows**
  - Windows 10+ includes PowerShell 5.x by default, which works. PowerShell 7 is recommended.
  - **Execution Policy (required on Windows)**  
    ```pwsh
    # If you cloned the Axmol repository:
    Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned -Force

    # If you downloaded the ZIP release:
    Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy Bypass -Force
    ```

- **macOS / Linux**
  - Run `setup.ps1` directly. (TIPS: `setup.ps1` can also be executed in **bash mode** on macOS/Linux.)

### 2. **Install Compiler Toolchain**

- **Windows**: Install **Visual Studio 2022 or 2026** with the **Desktop development with C++** workload.  
  - For UWP development, also enable the **WinUI application development tools** workload and include the optional component **C++ Universal Windows Platform tools**.

- **macOS**: Install **Xcode 14.2 or later**.  
- **Linux**: Ensure GCC/G++ is installed (Ubuntu 22.04+, Debian 12+, ArchLinux).  

### 3. **Run the setup script**
```pwsh
./setup.ps1
```
This will install dependencies and configure environment variables. Restart your terminal after completion.

### 4. **Create a new project**
```pwsh
axmol new -p dev.axmol.hellocpp -d ./projects -l cpp HelloCpp
```
- `-l` can be `cpp` or `lua`
- `--portrait` optional, generates a portrait project

### 5. **Build the project**
```pwsh
axmol
```
By default, this builds the host target on your development machine.  
Use the `-p` option to cross‑compile for a different platform.


---

## 📦 Common Build Commands

| Platform               | Example Command |
|------------------------|-----------------|
| Windows                | `axmol -p win32` |
| UWP                    | `axmol -p winuwp` |
| Linux                  | `axmol -p linux` |
| macOS x64              | `axmol -p osx -a x64` |
| macOS arm64            | `axmol -p osx -a arm64` |
| iOS (device)           | `axmol -p ios -a arm64 -c` |
| iOS (sim)              | `axmol -p ios -a x64 -sdk simulator` |
| Android APK            | `axmol -p android -a arm64` |
| Android AAB            | `axmol -p android -a arm64 -aab` |
| tvOS                   | `axmol -p tvos -a arm64 -c` |
| WASM                   | `axmol -p wasm` |
| WASM64(requires v3)    | `axmol -p wasm64` |

👉 Notes: 

- The default optimize flag is `-O2` (RelWithDebInfo), other build optimize flags: `-O0` (Debug), `-O1` (MinSizeRel), `-O3` (Release)
- The `axmol` command is a shorthand for `axmol build`. 
Use `axmol build -h` to see all available options and details.

---

## 🛠️ Optional IDE Integration

Axmol CLI covers all build needs. If you prefer IDEs:

- **Visual Studio (Windows)**: Run `axmol -c`, then open the generated solution file:  
  - **VS2022** → `build/ProjectName.sln`  
  - **VS2026** → `build/ProjectName.slnx`
- **Xcode (macOS/iOS/tvOS)**: Run `axmol -p osx/ios/tvos -c`, then open the generated `.xcodeproj`
- **Android Studio**: Run `axmol -p android -c`, then open `proj.android`

---

## ⚙️ Advanced Configuration / FAQ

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
