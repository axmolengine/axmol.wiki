# Extensions List

All the extension are active by default unless otherwise stated.

- **FairyGUI**: user Interface ([Website](https://www.fairygui.com) - [FairyGUI tests](https://axmol.netlify.app/wasm/fairygui-tests/fairygui-tests))
- **ImGUI**: user Interface ([Website](https://libgdx.com/wiki/graphics/2d/imgui))
- **Spine**: animation ([Readme](https://github.com/EsotericSoftware/spine-runtimes/blob/3e0471787ae839ae6603a1285aa36cefeedd0f64/spine-cocos2dx/README.md) / [Website](http://esotericsoftware.com))
- **Live2D**: animation ([Readme-JA](https://github.com/axmolengine/axmol/blob/dev/extensions/Live2D/Framework/README.md) / [English Community](https://community.live2d.com)) - OFF by default
- **Effekseer**: particle creator ([Website](https://effekseer.github.io/en/)) - OFF by default
- **Physics Nodes** ([Axmol Wiki page](https://github.com/axmolengine/axmol/wiki/2D-Physics-Engines-Information))
- **Particle 3D**
- **Asset Manager**
- **Inspector** ([Readme](https://github.com/axmolengine/axmol/blob/dev/extensions/Inspector/README.md))
- **Lua Libraries**
- **Cocostudio**

Deprecated: 

- **DragonBones** ([Website](https://dragonbones.github.io/en/index.html))
- **GUI**

More info in the [extensions Readme](https://github.com/axmolengine/axmol/blob/2.1/extensions/README.md).

## How to find more extensions

Need more extensions? Check our [Showcase Page](https://github.com/axmolengine/axmol/wiki/Made-in-Axmol).

## How to disable extensions

**FOR axmol-2.1.3+**: there is a new option available: `AX_EXT_HINT`, set it to `OFF` can disable all extensions by default, then you can enable one by one which extension do you required.

**UP TO axmol-2.1.2**: It is convenient to disable any extensions you may not require since it'll speed up the build. For example, this is what you add to your project's `CMakeLists.txt` to disable each one of the following extensions:

    set(AX_ENABLE_EXT_SPINE OFF CACHE BOOL "Build extension spine" FORCE)
    set(AX_ENABLE_EXT_COCOSTUDIO OFF CACHE BOOL "Build extension cocostudio" FORCE)
    set(AX_ENABLE_EXT_FAIRYGUI OFF CACHE BOOL "Build extension FairyGUI" FORCE)
    set(AX_ENABLE_EXT_ASSETMANAGER OFF CACHE BOOL "Build extension asset-manager" FORCE)
    set(AX_ENABLE_EXT_PARTICLE3D OFF CACHE BOOL "Build extension Particle3D" FORCE)
    set(AX_ENABLE_EXT_LUA OFF CACHE BOOL "Build lua libraries" FORCE)
    set(AX_ENABLE_EXT_DRAGONBONES OFF CACHE BOOL "Build extension DragonBones" FORCE)

Add this lines after `if(NOT DEFINED BUILD_ENGINE_DONE) # to test ProjectName into root project`, within that conditional block.

Related: [Axmol’s CMake Options](https://github.com/axmolengine/axmol/blob/dev/CMakeOptions.md)

## Extension-specific notes

### Spine

The Spine runtimes that work with Axmol are located at [https://github.com/axmolengine/spine-axmol](https://github.com/axmolengine/spine-axmol).  Several versions of the Spine runtime are supported with Axmol.  If there is a newer version of the Spine runtime that you require, then log an issue request against that repository. Please do not log the issue on the Esoteric Spine runtime repository, or on their forums, as they do not currently maintain the Axmol-compatible Spine run-times (although this may change in the future).

### ImGUI for Android

The ImGUI implementation for Android was a test implementation to try and see if ImGUI would work on that platform, since it was previously limited to desktop (Windows/OpenGL).  The input handling in the Android implementation of ImGUI may also not be working correctly, so there is little point in using it on that platform for the time being.

It would be best to disable ImGUI if you're building a project (including cpp-tests) for Android, at least until all these issues with the Android ImGUI implementation are addressed.

### ImGUI and ViewPorts 
Multi-viewports only support with RHI:GL backend on Win32 or MacOS

For more info about ImGUI with Axmol: 
[Extension: ImGUI](https://github.com/axmolengine/axmol/tree/dev/extensions/ImGui#the-imgui-extension-for-axmol)