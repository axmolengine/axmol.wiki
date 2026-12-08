# Frequently Asked Questions

## Index

- [About Axmol](https://github.com/axmolengine/axmol/wiki/FAQ#about-axmol)      
- [Installation and first steps](https://github.com/axmolengine/axmol/wiki/FAQ#installation-and-first-steps)   
- [Updating Axmol](https://github.com/axmolengine/axmol/wiki/FAQ#updating-axmol)   
- [Extensions and libraries](https://github.com/axmolengine/axmol/wiki/FAQ#extensions-and-libraries) 
- [Building](https://github.com/axmolengine/axmol/wiki/FAQ#building) 
- [Known issues](https://github.com/axmolengine/axmol/wiki/FAQ#known-issues)
- [3D related](https://github.com/axmolengine/axmol/wiki/FAQ#3d-related)           
- [Other general questions](https://github.com/axmolengine/axmol/wiki/FAQ#other-general-questions)              

***

## About Axmol

#### Q. Why Axmol was born? Why a fork of Cocos2d-x? And, is it different from Cocos Creator?

A. [Cocos2d-x](https://www.cocos.com/en/cocos2d-x) has not received updates since 2019, and it has been confirmed that it will no longer receive further updates, as all Cocos resources have been directed to Cocos Creator (a different engine with a visual interface, similar to Unity or Godot). Axmol serves as the solution for those who wish to continue working with Cocos2d-x in an updated manner, compatible with newer hardware, while keeping it open-source.

***

#### Q. What are the changes from Cocos2d-x to Axmol Engine?

A. In this [Wiki page](https://github.com/axmolengine/axmol/wiki/Axmol-vs-Cocos2d%E2%80%90x) we prepared a comparison between the two engines. For a full comprehensive list, please check the [full list here](https://github.com/axmolengine/axmol/blob/dev/CHANGELOG.md).

***

#### Q. I have a Cocos2d-x project. Can I convert it to Axmol Engine?

A. Of course. We've prepared a [Migration Guide](https://github.com/axmolengine/axmol/wiki/Cocos2d%E2%80%90x-migration-guide) in the Wiki for your reference.

***

#### Q. I have a SpriteKit project. Can I convert it to Axmol Engine?

A. We've prepared a [SpriteKit to Axmol Engine](https://github.com/axmolengine/axmol/wiki/SpriteKit-to-Axmol) guide in the Wiki for your reference.

***

#### Q. Where are the tutorials for Axmol Engine?

A. We have prepared a comprehensive list in this same Wiki: [Tutorials](https://github.com/axmolengine/axmol/wiki/Tutorials).

***

#### Q. Can I use my favourite IDE for Axmol, or I have to use Xcode / Android Studio?

A. As long as your IDE supports CMake (or has an extension for it), you can develop and build your Axmol game in it.

***

#### Q. What kind of memory management uses Axmol?

A. Axmol uses Reference Counting for historical reasons. In this Wiki, there is a comprehensive [Memory Management Tutorial](https://github.com/axmolengine/axmol/wiki/Memory-Management) available for reference. As of now, there are no current plans to adopt smart pointers, but we are open to proposals.

***

#### Q. Axmol is a C++ engine, so why there is a Lua option?

A. You can choose between C++ and Lua when creating a [new project](https://github.com/axmolengine/axmol/blob/dev/docs/DevSetup.md). The reason for choosing Lua is because it's a faster way of prototyping and testing ideas, as there are no compilation times. It's as easy as closing and reopening the application. If you want to work simultaneously with Lua and C++ in the same project, you'll need to use **toLua** (more instructions [here](https://github.com/axmolengine/axmol/blob/dev/tools/tolua/README.md)). 

***

## Installation and first steps

#### Q. In Windows, when executing Axmol PowerShell scripts (e.g. `setup.ps1`), I’m getting the error "`setup.ps1 cannot be loaded because running scripts is disabled on this system.`"

A. If you downloaded and installed Axmol from a ZIP file archive, then Windows systems will place restrictions on the content of that archive. In this case, Powershell scripts that exist in the archive are not trusted by Windows, unless you set the PowerShell ExecutionPolicy to allow for this, which you can read about in the [DevSetup](https://github.com/axmolengine/axmol/blob/dev/docs/DevSetup.md) guide.  

To avoid this issue, it may be more convenient to use git and clone the Axmol repository instead, since Windows will not have the same restriction on files created locally, as is the case with the git clone command. You will still need to set the PowerShell ExecutionPolicy to `RemoteSigned`, which will allow Windows to run the Powershell scripts, but this policy is more secure than the one required to run scripts from the ZIP archive.

***

#### Q. In MacOS, when executing the `axmol new` command inside PowerShell, a plain text file called `axmol` opens, and nothing else happens.

A. In some cases, if you downloaded and installed Axmol from a ZIP file archive, the executable permissions of the `axmol` file are removed. In order to avoid this, please extract the file using PowerShell's `Expand-Archive`. Doing that will preserve the executable permissions as indicated in [DevSetup](https://github.com/axmolengine/axmol/blob/dev/docs/DevSetup.md#2-get-the-source-code):

```
Expand-Archive -Path <path-to-downloaded.zip> -DestinationPath ./axmol -Force
```

Another option is to go to `axmol/tools/cmdline` in the terminal and manually restore the privileges with `chmod +x axmol`.

Cloning the Axmol repository from GitHub is another solution to consider, since it doesn't have this issue.

***

#### Q. In MacOS, when opening the project in Xcode and clicking over any file, I get a message indicating I have no permission to access it. Why is this happening?

A. You probably have your project inside the Documents folder. Go to `Settings` -> `Privacy & Security` -> `Files & Folders`, and under `Xcode`, activate the toggle `Documents folder`. The process is the same for any other OS protected folder (e.g. Desktop). Another option is to move the project out of the Documents folder, and set it in a specific folder (e.g. `dev`) somewhere else in your hard drive.

***

#### Q. Where are `CCString`, `CCDictonary` and many other Cocos2d-x nodes I can't find?

A. They have been deprecated. Please use the Standard Template Library (STL) instead. For more deprecated nodes, please check the [Migration Guide - Renamed Types section](https://github.com/axmolengine/axmol/wiki/Cocos2d%E2%80%90x-migration-guide#renamed-types).

***

#### Q. How can I add images, sounds and data to my game?

A. The location of the resources should be in the folder named "Content", and the build process will take care of copying those resources to the correct place. Do not add `Content/` in your paths. 

For adding extra folders inside the "Content" folder, you can write the full path when calling the file, or add the new paths with `FileUtils::getInstance()->addSearchPath("My Folder")`.

***

#### Q. How can I play sounds and music inside my game?

A. Axmol Engine has AudioEngine as an audio player. Please include `"audio/AudioEngine.h"` in your files.

***

#### Q. I need to save my player settings. What can I do?

A. You can use `UserDefaults` for that task, as is the easiest solution available. For more tailored solutions, you will need to access the writable path using `FileUtils::getWritablePath()` in order to save your database. For example, if the settings are stored in a SQLite database, then you could either create the database at runtime in the writable path, or package one with your application (in the Contents folder) and then copy it over to the writable folder when the app first runs.

***

#### Q. How can I print to console? `printf` and `log` doesn't work.

A. **UP TO Axmol v2.1.2**: Please use `AXLOG`. It works in a similar way than `printf`. You will need to convert any `std::string` with `.c_str()` and any `std::string_view` with `.data()` for using them with `AXLOG`. 

**FOR Axmol v2.1.3 onwards**: Please use `AXLOGD / AXLOGI / AXLOGW / AXLOGE`. Their format is in the same style than `fmtlib` or C++20 `std::format`, and no longer requires converting `std::string` with `.c_str()` or `std::string_view` with `.data()`.

- Implemented a new logging system API: `ax::setLogLevel(ax::LogLevel)` and `ax::setLogFmtFlag(ax::LogFmtFlag)` in order to control
logging level, prefix style, or to enable colorful log text.
- `axmol::log` was removed. `axmol::print` and `AXLOG` are left for compatibility purposes and marked as `DEPRECATED`. 

As an alternative for Windows, inside `main.h` add `#define USE_WIN32_CONSOLE` or inside `main.cpp` uncomment or add this code:
```cpp
AllocConsole();
freopen("CONIN$", "r", stdin);
freopen("CONOUT$", "w", stdout);
freopen("CONOUT$", "w", stderr);

/* since axmol-2.1.3 just use follow code instead above 4 lines, it will create a RAII object 
of `EmbedConsole` at current function execution line.*/
#include "platform/win32/EmbedConsole.h"
```
`AllocConsole` will create a console window every time you launch your game's executable, `freopen` directs the `stdin`, `stdout`, and `strerr` to the same console window.

***

#### Q. How can I add new cpp classes to my project? Do I have to add them to `CMakeLists.txt`?

A. The default `CMakeLists.txt` that is generated from the template project utilizes GLOB/GLOB_RECURSE, so you don't need to add a reference to the files manually in the `CMakeLists.txt`. 

Using Windows as an example, to ensure that the Visual Studio project is regenerated with the references to those new source files, then you need to run the `axmol build` command you initially ran to generate the project, but this time with the `-f` parameter.  For example: `axmol build -p win32 -c -f` or `axmol -p win32 -c -f` (since build is the default command). If you don't use GLOB in your `CMakeLists.txt` ([possible reasons](https://stackoverflow.com/questions/1027247/is-it-better-to-specify-source-files-with-glob-or-each-file-individually-in-cmak)), and you add references to the source files to `CMakeLists.txt`, then you use the `axmol build` command without the `-f`: `axmol build -p win32 -c`.

***

## Updating Axmol

#### Q. How can I update my Axmol project after switching to a newer version of engine?

A. We recommend creating a new project of the same name with the newer version of the engine, and commit it to a temporary source control repository (e.g. using Git). Then, copy the contents of your existing project on top of this newly created project. Using the source control tooling you can easily see what changes have been made versus your own version, since you're comparing it with the temporary repository. You can also see which files are no longer required in the new template, since the temporary repository won't have them in there. 

Please avoid updating by simply overwriting your existing project with the files from a newly generated project. The issue is that you won't know if there are files that are no longer required in the new project, since there is no way to tell if they exist in the new project or not without manually checking. 

***

## Extensions and libraries

#### Q. What extensions are included with Axmol, and how can I disable the ones I don't need?

A. Axmol Engine include many extensions, like Spine or Live2D. Please check our [Extensions Wiki page](https://github.com/axmolengine/axmol/wiki/Extensions).

***

#### Q. How can I add external libraries or frameworks to my project?

A. Please check our [Adding External Libraries and Frameworks](https://github.com/axmolengine/axmol/wiki/Adding-External-Libraries-and-Frameworks) page.

***

## Building

#### Q. What should I do if axslcc reports errors while compiling shaders?

A.
First, check whether all CI jobs in the main Axmol Engine repository are passing. If they are, the issue is likely caused by a mismatch between your local Axmol Engine branch and the axslcc version you are using. Make sure you always run setup.ps1 after switching branches in your local repository. Additionally, if you switch from the dev branch to axmol-2.10.0 or any earlier version, you must update 1k/build.profile by changing `axslcc=1.9.6+` to `axslcc=1.9.6`.

***

#### Q. How to build and run iOS arm64 simulator?

A. Please do the following:  

1. `axmol -p ios -a 'arm64' -sdk 'simulator' -c`
2. Open the generated axmol.xcodeproj in Xcode.
3. Select the target iOS Simulator (arm64) and click Build & Run.

***

#### Q. For Android, how to build a release signed `apk` or `aab` using Axmol command line?

A. Please use the following:

- apk: `axmol -p android -xc "-PKEY_STORE_FILE=path/to/store_file,-PKEY_STORE_PASSWORD=your_store_pass,-PKEY_ALIAS=your_key_alias,-PKEY_PASSWORD=your_key_pass"`
- aab: `axmol -p android -aab -xc "-PKEY_STORE_FILE=path/to/store_file,-PKEY_STORE_PASSWORD=your_store_pass,-PKEY_ALIAS=your_key_alias,-PKEY_PASSWORD=your_key_pass"`

***

#### Q. For Android, I can't build the `apk` in Powershell 5, what can I do?

A. Using Powershell 5 is not recommended since it can't uncompress `cmdlinetools` zip during the setup for Android, so please use Powershell 7.

***

#### Q. In MacOS, I can't build my app for wasm, getting the error `tool or SDK not found`.

A. Usually this is caused when python3 is installed using brew.  
**Alternative Solutions**:  
- Option A:. **Create a symlink from `python` to `python3`:**
   ```bash
   ln -s /opt/homebrew/bin/python3 /opt/homebrew/bin/python
   ```
- Option B: Uninstall the Homebrew-installed Python 3 (e.g., version 3.13):
   ```
   brew uninstall --force python@3.13
   ```
   Then install Python directly from the [official website](https://www.python.org/downloads/macos/).

***

#### Q. How can I run `lua-tests`?

A. `lua-tests` share resources with `cpp-tests`, so please build `cpp-tests` first to ensure the shader resources are compiled properly for the target platform. **UPDATE:** from dev(v3) branch, you can run `lua-tests` without building `cpp-tests`.

***

#### Q. How can I do unit testing in my project?

A. Please add `_AX_TESTS` in `CMakeLists.txt` and set it to `ON` (as seen in [PR #3121](https://github.com/axmolengine/axmol/pull/3121)), or alternatively you can build using `axmol build -xc "-D_AX_TESTS=ON"`. Also, please check the [unit-tests README.md](https://github.com/axmolengine/axmol/blob/release/2.x/tests/unit-tests/README.md).

***

## Known issues

#### Q. How can I change the font size of a `Label::createWithTTF` after the initialization?      

A. Right now there is no direct way to change the font size after the label is created. A workaround is to use `Label::getTTFConfig()`, set the `fontSize` field, then call `Label::setTTFConfig()`.  Please note the method `setSystemFontSize()` only works for system fonts.

***

#### Q. The images/text in my game appear blurry. How can I make them sharp?      

A. For pixel art games and games that need pixel-perfect resolutions or scaling without aliasing, please use `sprite->getTexture()->setAliasTexParameters()` after loading the texture. 

If the font used results in blurry text, then a possible work-around is to double the font size, and then scale it to half the size, which may sharpen the text. For example:
```
// blurry text using this code
auto label = Label::createWithTTF("MyFont.ttf", fontSize, TextHAlignment::LEFT, maxLineWidth);
label->setLineHeight(maxLineHeight);
// ...

// try this work-around instead
auto label = Label::createWithTTF("MyFont.ttf", fontSize * 2, TextHAlignment::LEFT, maxLineWidth* 2); // scale font and max line width by 2
label->setLineHeight(maxLineHeight * 2); // scale max line height by 2
label->setScale(0.5f);
// ...
```

***

#### Q. Android Studio gives me the warning `Android 16 KB alignment: APK (name) is not compatible with 16 KB devices`. What should I do? 

A. Android now requires all `.so` files (e.g. `libc++_shared.so`) to be compiled with 16 KB page alignment as seen [here](https://developer.android.com/guide/practices/page-sizes). Axmol Engine versions before v2.3.0 are 4 KB, so it's recommended to update. By default, Axmol's dynamic link to C++ is standard on Android, so there are two actions to take:

- Update the NDK to r23d+ (which is contains 16 KB aligned `libc++_shared.so`), since previous NDKs are 4K aligned
- Compile with extra link flags in order to ensure the build `.so` files are 16K aligned

Compiling an Axmol app using the command `zipalign -c -P 16 -v 4 APK_NAME.apk` (provided by Google official docs [here](https://developer.android.com/guide/practices/page-sizes#ndk-build)) tested successfully, but the Android Studio warning keep appearing nevertheless, so it might be an Android Studio bug. 

An extra way to verify if everything is correct is to install the Axmol `.apk` in an Android emulator aligned to 16 KB. Please check [the official Google docs](https://developer.android.com/guide/practices/page-sizes#test) for extra information about this.

***

#### Q. On Android, when using 3 or more simultaneous touch points, `touchEnd` or `touchCancel` events are not received. Is this an Axmol bug?

A. No. This is caused by the Android system intercepting certain multi-touch gestures at the OS level. On many devices and OEM ROMs (e.g., Xiaomi, OPPO, vivo, Huawei), three-finger gestures such as screenshot or split-screen are handled by the system before the events reach your app. When this happens:

- The system may send an `ACTION_CANCEL` to your app for the current touches, or
- It may consume the events entirely, so no `touchEnd` or `touchCancel` is dispatched to the app.

This is a system limitation, not an Axmol Engine bug.

**Workarounds:**
- Avoid binding critical gameplay actions to 3+ finger gestures.
- Provide in-app guidance for users to disable system three-finger gestures in device settings if possible.
- Listen for `touchCancel` in your code and clean up active touches to prevent stuck states.
- If you control the native layer, you can attempt to intercept multi-touch in `Activity`/`View`, but many ROMs intercept too early for this to work reliably.

Since this behavior is enforced by the Android OS or OEM firmware, there is no universal fix that can be applied from within Axmol.

***

#### Q. I'm experimenting some sprite jittering issues, what can I do?

A. You can try to turn on `vsync` (`OFF` by default up to v2.1.5, `ON` by default fom 2.2.0 onwards - Check [#2118](https://github.com/axmolengine/axmol/pull/2118)). 

```
void AppDelegate::initGLContextAttrs()
{
    // set OpenGL context attributes: red, green, blue, alpha, depth, stencil, multisamplesCount
    GLContextAttrs glContextAttrs = {8, 8, 8, 8, 24, 8, 0};
    glContextAttrs.vsync = true;

    GLView::setGLContextAttrs(glContextAttrs);
}
```

For desktop apps, it can be an option for the user to turn on or off at runtime. Please be aware it adds some overhead, so for games that require very small input lag, it may not be an option.

***

#### Q. In my landscape app for Android, after coming back from the background to the foreground, sometimes the image is shifted to the top left. Is there something I can do to avoid it?

A. Sometimes, when coming back to the app from the menu, the OS swaps the values for the screen height and width. 
EDIT: This issue was resolved in axmol-3.0.0 (unrelease yet in dev branch).

_Expected (correct) output_             
![size-issue-1s](https://github.com/user-attachments/assets/f7dfd93e-00da-45ef-ae9b-a30828cfad02)      
         
_Actual (incorrect) output_     
![size-issue-2s](https://github.com/user-attachments/assets/c19ff948-182e-4bab-bd3d-054992e165cc)

To reproduce the issue, please follow these steps:

- Using `android:screenOrientation="sensorLandscape"` in the `AndroidManifest`, connect an Android device to your computer, and make sure the screen is locked. Run the app from Android Studio while the screen is locked on the phone. When you see that it has started in Android Studio, unlock your device, and you should see the problem. 

This is an issue we'll try to compensate at the engine level, but for the time being, something similar to the following code will return the view to the correct width and height. Please modify the necessary elements to adapt it based on how you handle the resolution policy.

```
void AppDelegate::applicationScreenSizeChanged(int newWidth, int newHeight) 
{
    if (newWidth > 0 && newHeight > 0) {
        auto director = Director::getInstance();
        auto glView = director->getGLView();
        if (glView) 
        {
            Size frameSize = glView->getFrameSize();
            if (!frameSize.equals(Size(newWidth, newHeight))) 
            {
                glView->setFrameSize(newWidth, newHeight);
                glView->setDesignResolutionSize(designResolutionSize.width, designResolutionSize.height, 
                                                glView->getResolutionPolicy());
            }
        }
    }
}
```      

***

#### Q. When using a `ui::TextField` for the user to input important information (e.g. user and password), the suggestion bar of the keyboard shows what the user is writing. What can I do to avoid it?

A. In this case, `ui::EditBox` should be used instead of `ui::TextField` (or `ui::TextFieldEx`). Both nodes have the same function, but `ui::EditBox` is the one that has closer access to the OS and to the keyboard functions (avoiding suggestions in password inputs, for example). Maybe in the future `ui::TextFieldEx` will be updated, but so far we recommend `ui::EditBox` if you need more control.

***

## 3D related

#### Q. When implementing normal mapping with the default shader, it doesn't work with models imported from Blender. What can I do?

A. When exporting the `.fbx` file in Blender, please select the checkbox that says "Bitangent".

***

#### Q. Reflections looks odd when creating physically based rendering materials. What can I do?

A. When creating a cubemap in Axmol, the faces automatically are converted to `RGBA8`. In order to use the radiance and irradiance cubemaps for reflections, they must be in the format `GL_RGB16F`.

***

## Other general questions

#### Q. How to add Axmol as a git submodule?

A. After creating a new project, run the following commands:
```
git submodule add https://github.com/axmolengine/axmol axmol
git submodule init
git submodule update
```

This will add the "axmol" folder in your project, and CMake will automatically detect this and use it as part of your project, instead of using the Axmol installation in the environment path.  This will still use the tools from the Axmol in the environment path, but if you wish to use the tools within the `<project path>/axmol/tools/` path, then you have several options, such as:

Use the `axmol` command using the local copy, such as `<project path>/axmol/tools/console/axmol build ...`

or

Add a Powershell script in your local folder (in this example, it would be named `axmol.ps1`):
```
$localAxmol = (Join-Path $PSScriptRoot 'axmol/tools/console')

if (Test-Path -Path $localAxmol) {
    $scriptPath = (Join-Path $localAxmol '/axmol.ps1')
    Invoke-Expression "$scriptPath $args"
} else {
    Invoke-Expression "axmol $args"
}
```

Then in the project path, you the script via `./axmol` (the `./` is important, since you want to run the local script).  For example: 
`./axmol build -p win32 -c`

If it detects the local axmol folder, then it will use that along with the tools within it rather than the Axmol installation in the environment path.  Note that doing this will mean you may not be using the latest version of the tools, since it will utilizing the tools within the local axmol folder in the project.

***

#### Q. How can I clean third party prebuilt folders?

A. Please use `git clean 3rdparty -dfx`

***

#### Q. How to switch a third party mirror to gitee or atomgit?

A. 

- For version less or equal to `axmol-v3-416aaec`: Create an empty file with `1k/.gitee`
- For version greater than `axmol-v3-416aaec`: `echo atomgit >1k/.active-mirror`
- For versions ≥ 3.0.0-alpha10, add or update `active_mirror=atomgit` in `1k/.env`

***

#### Q. Why ndk-r23, and when Axmol will update the Android NDK to the latest LTS edition?

A. The ndk-r23c version of the Android NDK is the last one that can build Android apps that can run on devices with Android 4.2 and later. The update to the latest version may happen be when we start using the C++23 standard (expected 2026~2029+).     

**UPDATE**: the branch `wip-v3` already set default ndk version to r27c and android minSDK to `21`  
**UPDATE**: since Axmol v2.3.0 the default NDK version is r23d, which for build 16KB page size support apps can run on new Android 15 devices.

***

#### Q. What does the name `Axmol` stands for?

A. The Axmol word structure is as follows:   
- `a`: one  
- `x`: unknown, or comes from Cocos2d-x  
- `mol`: molecule
- Pronunciation: `/æksmoʊl/`
- Axmol is an engine with various low level capabilities, like molecules in our real world.

***

#### Q. How can I contribute with the project or make a donation?

A. Please check our [How to Contribute page](https://github.com/axmolengine/axmol/wiki/How-to-contribute-%E2%80%90-Donate).

***

#### Q. I have a question that is not in the FAQ. What can I do?

A. You can search for more questions in [GitHub Discussions](https://github.com/axmolengine/axmol/discussions). If you can't find it there, please read here some indications about [how to make questions](https://github.com/axmolengine/axmol/blob/dev/CONTRIBUTING.md).