For v2.3.0+ of Axmol, the project template has changed, so any projects being moved to that version need to be updated. Most of the changes are in the `proj.android` folder, such as `app/build.gradle`. Also, a file named `.axproj` now exists in the root of the project, which is where all the configuration goes (such as the NDK version, min SDK, etc. for Android).

Please take in account the following indications:

- For Android, the `org.axmol` namespace has changed to `dev.axmol`. In `CMakeLists.txt`:      
```
config_android_shared_libs("org.axmol.lib" "${CMAKE_CURRENT_SOURCE_DIR}/proj.android/app/src")
```    
now becomes as follows:      
```
config_android_shared_libs("dev.axmol.lib" "${CMAKE_CURRENT_SOURCE_DIR}/proj.android/app/src")
```     

