# Axmol vs Cocos2d-x: Major Changes Through v3 beta1

This page is a migration reference for developers with existing **Cocos2d-x v4.0** projects. It summarizes the major changes accumulated in Axmol through the **v3 beta1 feature scope**, including improvements introduced before v3.

**Snapshot:** September 28, 2026, based on Axmol `dev` at [`9f82197c83`](https://github.com/axmolengine/axmol/commit/9f82197c83f8b82a783bc02f0d46e19dd0f0ae19). The major v3 beta1 features are integrated; final cleanup and release preparation are ongoing. This page does not imply that beta1 has already been released.

**Maintenance policy:** This is a fixed comparison, not a continuously updated feature catalog. After this snapshot is finalized, changes are limited to correcting errors, documenting omissions within this version scope, and repairing links. Features introduced after this scope belong in release notes and version-specific documentation.

## At a glance

| Area | Cocos2d-x v4.0 baseline | Axmol through v3 beta1 |
| --- | --- | --- |
| Game development | C++ and Lua; 2D and 3D scene APIs | C++ and Lua; continued development of both 2D and 3D capabilities |
| C++ standard | C++11 | C++23 on v3; stable Axmol v2 LTS uses C++20 |
| Graphics | Metal and OpenGL-family rendering | Dynamic RHI with Metal, Vulkan, D3D11, D3D12, and OpenGL-family backends |
| Shader workflow | Existing Cocos2d-x shader assets and backend conventions | HLSL-first `axslcc` workflow for the different rendering backends |
| Web deployment | Not an official v4.0 deployment target | WebAssembly, WebGL 2.0, and wasm32/wasm64 build targets |
| Windows / Xbox | Existing Windows desktop workflow | Additional Windows architectures and WinUWP, including Xbox deployment through UWP |
| Integrated 2D physics | Chipmunk-backed scene physics and legacy Box2D integration | Box2D v3; redesigned integrated 2D physics APIs |
| Integrated 3D physics | Bullet | Jolt |
| Lua bindings | tolua-based tooling and bindings | sol2-based runtime and a C#/ClangSharp generator with JSON module policies |
| Video playback | Android and iOS implementations | Video rendered through a shared MediaEngine abstraction, with additional desktop and WebAssembly implementations |

Both projects have 2D and 3D foundations. This comparison describes the evolution of those foundations; 3D itself is not presented as an Axmol-only feature.

## 1. Rendering and shaders

### Major additions and redesigns

| Change | What it means for an existing project |
| --- | --- |
| **Dynamic RHI and multiple compiled backends — v3** | A platform build can include multiple graphics backends. Custom code that accesses renderer internals must be adapted to the v3 RHI. |
| **Vulkan — v3** | An additional rendering backend for Windows, Linux, and Android. |
| **D3D11 and D3D12 — v3** | Native Direct3D backends for Windows and WinUWP. |
| **HLSL-first shaders — v3** | `axslcc` compiles HLSL to the formats required by D3D11, D3D12, Vulkan, Metal, and OpenGL/ES. Existing custom GLSL shaders require migration. |
| **Shader reflection and semantic-based vertex inputs — v3** | Vertex input semantics and resource reflection replace assumptions tied to old shader variable names or backend-specific bindings. |
| **Shared vertex layout management — v3** | `VertexLayoutManager` provides built-in layouts and cached custom layouts. Custom draw commands should use the new layout descriptors and shader semantic conventions. |
| **Portable shader target macros — v3** | Backend-specific shader branches use `AXSLC_TARGET_HLSL`, `AXSLC_TARGET_SPIRV`, `AXSLC_TARGET_MSL`, `AXSLC_TARGET_GLSL`, and `AXSLC_TARGET_ESSL`. Replace legacy `METAL`/`GLES2` shader assumptions when porting. |
| **Separate sampler objects and sampler registry — v3** | Sampling state is managed independently of texture data. Custom shaders and texture-filtering code should follow the v3 sampler model. |
| **Texture arrays and expanded instanced drawing — v3** | The RHI exposes native texture array resources and instanced draw operations. Custom rendering code can use these APIs where appropriate. |
| **Texture binding arrays across backends — v3** | Shader resource arrays such as `Texture2D u_details[4]` are part of the cross-backend workflow. These are distinct from layered texture resources; custom `SamplerState` arrays remain unsupported. |
| **Cross-backend compute pipeline — v3** | Compute shaders, storage buffers, and dispatch support enable workloads such as Effekseer GPU particles. Availability depends on backend/device capabilities; GL compute needs OpenGL 4.3 or OpenGL ES 3.1. |
| **Modern OpenGL-family baseline** | Desktop OpenGL 3.3 and OpenGL ES 3.0 are the ordinary graphics baselines; WebAssembly uses WebGL 2.0. v3 drops the GLES 2.0 path. |
| **ANGLE integration on Windows / WinUWP** | The GL path can use ANGLE; Direct3D backends are separate options. A build's GL profile and target determine the applicable path. |
| **Pixel-format handling — v3** | Removal of the old default pixel-format policy improves handling of grayscale PNGs. Recheck code that forces image conversion or assumes every texture uses an RGBA format. |
| **Program selection for more render objects — v3** | `ParticleSystemQuad`, as well as sprites, selects a built-in program according to its texture. Review custom program overrides when moving to the new resource model. |
| **DrawNode buffer reuse — v3** | Dirty geometry triggers buffer updates; buffers are reused until additional capacity is needed. Custom drawing integrations should follow the revised command and buffer APIs. |

### Default compiled backend sets in v3

The following defaults apply when `AX_RENDER_API` resolves from `auto`:

| Platform | Backends enabled in the build |
| --- | --- |
| Windows | D3D11, D3D12, Vulkan, GL |
| Linux | Vulkan, GL |
| Android | Vulkan, GL |
| WinUWP | D3D11, D3D12, GL |
| iOS / macOS / tvOS | Metal |
| WebAssembly | GL, exposed through WebGL 2.0 |

GL means OpenGL or OpenGL ES according to the platform and configuration. These are compiled backend sets, not a statement of runtime selection priority. Use `AX_RENDER_API` to select a subset when needed. Existing CMake caches with an explicit backend selection retain that selection.

References: [RHI build configuration](https://github.com/axmolengine/axmol/blob/9f82197c83f8b82a783bc02f0d46e19dd0f0ae19/axmol/CMakeLists.txt), [HLSL specification](https://github.com/axmolengine/axmol/blob/9f82197c83f8b82a783bc02f0d46e19dd0f0ae19/docs/hlsl-spec.md), and [HLSL FAQ](https://github.com/axmolengine/axmol/blob/9f82197c83f8b82a783bc02f0d46e19dd0f0ae19/docs/hlsl-faq.md).

## 2. Platforms, architectures, and display handling

- **WebAssembly:** browser deployment, online test applications, asset preload/cache options, and configurable threading. Browser platform constraints still apply.
- **wasm64 — v3:** a build target in addition to wasm32. Deployment requires a browser/runtime with the corresponding WebAssembly memory64 support.
- **WinUWP and Xbox:** an additional deployment path through UWP. This does not claim support for every console platform or every Xbox development environment.
- **Windows architectures:** x86, x64, and arm64; Windows arm64 is a v3 addition.
- **Linux architectures:** x64 and arm64; Linux arm64 is a v3 addition. Linux already existed in Cocos2d-x, so it is not treated as an entirely new Axmol platform.
- **Apple Silicon and current Android architectures:** support for macOS arm64 and Android x86/x64/armv7/arm64 workflows, alongside current Apple device and simulator targets.
- **Linux Wayland — v3:** an optional build path controlled by `AX_ENABLE_WAYLAND`.
- **HiDPI — v3:** improved display scaling on Windows, Linux, and WebAssembly, relevant to window sizing, pointer coordinates, and text/UI clarity.
- **Modern toolchains and deployment profiles:** v3 requires C++23-capable tools. At this snapshot, the Android build profile selects NDK r27d and defaults to minimum API 23. Existing projects targeting older devices must review these requirements rather than copy their old build settings unchanged.
- **iOS deployment target:** the iOS toolchain defaults to iOS 13.0 for ordinary non-armv7 builds with Xcode 14.3 or later. Older-toolchain fallback branches are still present; this is not a claim that every legacy deployment override has been removed.

References: [build profiles](https://github.com/axmolengine/axmol/blob/9f82197c83f8b82a783bc02f0d46e19dd0f0ae19/1k/build.profiles) and [build options](https://github.com/axmolengine/axmol/blob/9f82197c83f8b82a783bc02f0d46e19dd0f0ae19/CMakeOptions.md).

## 3. Physics

| Change | Migration impact |
| --- | --- |
| **Box2D v3 integrated — v3** | Box2D is the integrated 2D physics backend. The updated implementation and its test integration are available in `dev`. |
| **Chipmunk removed — v3** | Chipmunk-dependent code and the old Chipmunk-backed scene physics implementation require migration. |
| **Redesigned 2D physics API — v3** | The current API includes `PhysicsWorld2D`, `Rigidbody2D`, `Collider2D`, `Joint2D`, and `ContactEvent2D`. This is not a source-compatible replacement for the old `PhysicsBody`/`PhysicsShape`/`PhysicsJoint` API. |
| **Jolt integrated — v3** | Jolt replaces Bullet as the 3D physics backend. Code using Bullet objects directly must be rewritten; review the new engine physics abstractions as well. |
| **Physics node extension — v3** | Optional scene-node integration is provided separately from the physics modules. |

References: [2D physics API](https://github.com/axmolengine/axmol/tree/9f82197c83f8b82a783bc02f0d46e19dd0f0ae19/axmol/physics/2d), [3D physics API](https://github.com/axmolengine/axmol/tree/9f82197c83f8b82a783bc02f0d46e19dd0f0ae19/axmol/physics/3d), and [dependency versions](https://github.com/axmolengine/axmol/blob/9f82197c83f8b82a783bc02f0d46e19dd0f0ae19/3rdparty/README.md).

## 4. C++, Lua, input, and core APIs

- **Modern C++:** the baseline advances from Cocos2d-x's C++11 to C++23 in Axmol v3, following C++20 in Axmol v2. A compiler upgrade is part of migration.
- **Naming and module evolution:** application code uses the `ax` namespace and Axmol headers. v3 includes further type, directory, enum, and API changes; engine-internal code needs more than a namespace substitution.
- **Enum migration — v3:** enum definitions and enumerator names have evolved, with PascalCase in newer APIs and uppercase names retained in other APIs. Update each use from its current definition rather than applying a blanket casing conversion.
- **Color types — v3:** `Color32` replaces the old byte-color types, including `Color4B` and `Color3B`. Update constructors, conversions, and public interfaces that expose them.
- **Object ownership utilities:** `RefPtr` and `WeakPtr` are available for Axmol object lifetime management. The reference-counted object model remains; migration does not replace it wholesale with standard smart pointers.
- **Lua 5.5 — v3:** the default plain-Lua runtime is upgraded, with LuaJIT remaining an optional build choice where supported. Review language differences, native modules, and runtime-specific assumptions.
- **Lua binding replacement — v3:** tolua-based bindings are replaced by a sol2-based runtime. Custom tolua glue must be ported.
- **New binding generator — v3:** `axmol genbindings` runs the PowerShell/C#/ClangSharp workflow. JSON policies define modules and binding rules; generated API manifests support review. Custom bindings should migrate away from the old Python/INI workflow.
- **Lua callback lifetime handling — v3:** the binding runtime manages callback ownership, state shutdown, and borrowed callback arguments. Custom code retaining Lua callbacks must follow the new runtime's lifetime rules.
- **Unified input — v3:** `InputSystem` centralizes pointer, keyboard, and text-input integration, with related changes to text fields and multi-touch control. Custom input and native UI adapters need review.
- **Legacy API cleanup:** obsolete APIs and compatibility paths have been removed or changed across Axmol releases. Compile the project against the target version and follow the migration guides for the specific replacements.
- **Legacy utility replacements — v3:** the old `StringUtils::format` and `AsyncTaskPool` APIs are absent from the current core. Formatting helpers now include the `{fmt}`-based `axmol/tlx/format.hpp`; projects using old task APIs need to adapt their task scheduling rather than retain an obsolete header dependency.
- **Standard filesystem integration:** current toolchains use `std::filesystem` through Axmol's filesystem wrapper. The wrapper still retains a `ghc::filesystem` fallback for iOS deployment targets below 13 and NDK versions below 22; it is not accurate to describe ghc as completely removed.

References: [Lua generator guide](https://github.com/axmolengine/axmol/blob/9f82197c83f8b82a783bc02f0d46e19dd0f0ae19/tools/lua-bindings/README.md), [Lua runtime](https://github.com/axmolengine/axmol/tree/9f82197c83f8b82a783bc02f0d46e19dd0f0ae19/extensions/scripting/lua-bindings/runtime), and [InputSystem](https://github.com/axmolengine/axmol/blob/9f82197c83f8b82a783bc02f0d46e19dd0f0ae19/axmol/base/InputSystem.h).

## 5. Build and development workflow

- **Cross-platform command line:** `axmol` provides project creation, building, running, and binding generation, backed by CMake and the 1kiss build tooling.
- **Dependency and tool setup:** `setup.ps1` and platform build profiles provide a shared setup workflow for compilers, SDKs, shader tools, and dependencies.
- **Modern templates:** C++ and Lua projects use Axmol's current templates and platform settings. Starting from a new template is useful when an old project's build files carry obsolete settings.
- **Prebuilt-engine linking workflow:** applications can link an existing engine build through `AX_PREBUILT_DIR`; this is distinct from a promise of official prebuilt packages for every platform.
- **Modular extensions and feature flags:** optional functionality can be enabled or excluded through CMake options. Check each extension's defaults and platform support.
- **Shader compilation integrated with builds:** custom shader assets participate in the `axslcc` workflow rather than relying on the old project-specific shader setup.
- **Diagnostics:** optional inspector and Tracy profiling integration are available for development workflows.

Reference: [setup and building guide](https://github.com/axmolengine/axmol/blob/9f82197c83f8b82a783bc02f0d46e19dd0f0ae19/docs/DevSetup.md).

## 6. Media, audio, networking, and persistence

- **Video as a texture:** the shared MediaEngine abstraction supplies video frames for rendering, instead of relying solely on a native video overlay. Existing native-overlay assumptions need review.
- **Additional video platforms:** implementations include Android, Apple platforms, Windows, Linux, and WebAssembly. The backend and enabled options determine the available codecs and behavior.
- **Windows video:** Media Foundation integration provides a Windows video implementation.
- **Linux video:** optional libVLC integration provides a Linux video implementation.
- **WebAssembly video — v3:** browser-backed video is integrated with VideoPlayer; browser media formats, playback policy, and cross-origin permissions still apply.
- **AudioEngine evolution:** OpenAL Soft integration and updated decoding support include additional WAV variants and optional Opus playback. Review dependencies and licensing for the selected audio configuration.
- **Concurrent HTTP:** HttpClient is reimplemented on yasio, replacing the legacy HTTP execution implementation. Retest custom networking integrations and lifecycle assumptions.
- **Memory-mapped UserDefault storage:** the persistence implementation uses `mio`, with handling for legacy XML data. Projects with custom storage or migration logic should verify their existing files.
- **Resource parsing:** updated XML/plist handling includes pugixml; JSON infrastructure includes simdjson and an independent JsonWriter implementation in v3. JsonWriter no longer depends on RapidJSON, although other integrations still use RapidJSON. Code coupled to old parser types needs adaptation.

References: [media implementations](https://github.com/axmolengine/axmol/tree/9f82197c83f8b82a783bc02f0d46e19dd0f0ae19/axmol/media), [HttpClient](https://github.com/axmolengine/axmol/blob/9f82197c83f8b82a783bc02f0d46e19dd0f0ae19/axmol/network/HttpClient.cpp), and [UserDefault](https://github.com/axmolengine/axmol/blob/9f82197c83f8b82a783bc02f0d46e19dd0f0ae19/axmol/base/UserDefault.cpp).

## 7. Text, textures, and extensions

- **Text rendering:** continued FreeType-based SDF text improvements, a configurable SDF atlas generator, and fixes to text sizing and effects.
- **Apple HVF fonts — v3:** FreeType integration includes Apple Hierarchical Variable Font support, relevant to fonts such as PingFangUI. Availability depends on the HVF SDK/library detected by the build.
- **Compressed textures:** ASTC and ETC2 loading, including software decode paths when the corresponding hardware format is unavailable. Check texture format requirements on each target device.
- **SVG — v3:** an optional SVG extension provides SVG-to-sprite integration.
- **FairyGUI:** an integrated alternative for authoring game UI.
- **ImGui and inspector:** optional development UI and scene inspection integration. v3's ImGui platform integration includes WinUWP, Android, iOS, and WebAssembly through the Axmol platform adapter, alongside GLFW-based desktop integration.
- **Spine 4.3 — v3:** an updated runtime integration. Existing exported skeleton assets must match the runtime version and applicable Spine licensing.
- **Live2D:** optional integration; its Core SDK does not supply WinUWP or WebAssembly libraries at this snapshot, so support is not universal.
- **Effekseer 1.80.x — v3:** an updated optional effects integration, including GPU particles through the compute-capable rendering path.
- **Legacy content support:** CocosStudio `.csb` loading and other inherited extensions remain available as configured. DragonBones and the traditional GUI extension are marked deprecated; do not assume every inherited extension is a recommended choice for new work.

Reference: [extension versions, status, and licenses](https://github.com/axmolengine/axmol/blob/9f82197c83f8b82a783bc02f0d46e19dd0f0ae19/extensions/README.md).

## 8. Experimental capability within this snapshot

**VR / OpenXR — v3:** optional VR rendering, OpenXR scene composition, and XR controller input are integrated as experimental functionality. `AX_ENABLE_VR` and the dependent OpenXR option are off by default. Their presence does not imply production support on every platform or headset.

No unimplemented roadmap item is counted as an available feature in this comparison.

## Migrating an existing Cocos2d-x project

1. **Choose the target version.** Axmol v2 LTS and v3 have different compiler requirements and compatibility boundaries. This page describes changes through v3 beta1, not the capabilities of v2 alone.
2. **Review the build and platform requirements.** Update toolchains, templates, deployment targets, and third-party libraries before porting application code.
3. **Identify the integrations that need adaptation.** Prioritize custom shaders/rendering, Chipmunk or Bullet physics, tolua bindings, legacy color types, and native input/video code.
4. **Follow the migration instructions and test your game.** A feature comparison explains why migration may be useful; it does not establish source compatibility or replace application testing.

- [Cocos2d-x migration guide](https://github.com/axmolengine/axmol/wiki/Cocos2d%E2%80%90x-migration-guide)
- [Axmol v3 migration guide](https://github.com/axmolengine/axmol/wiki/axmol-v3-migrate-guide)
- [Historical Axmol changes through this snapshot](https://github.com/axmolengine/axmol/blob/9f82197c83f8b82a783bc02f0d46e19dd0f0ae19/CHANGELOG.md)
- [Release notes](https://github.com/axmolengine/axmol/releases) for changes after this page's fixed scope

Axmol retains the MIT license for its engine code. Third-party runtimes and optional extensions have their own licenses; review the [dependency license overview](https://github.com/axmolengine/axmol/blob/9f82197c83f8b82a783bc02f0d46e19dd0f0ae19/3rdparty/README.md) and extension licenses when shipping a migrated game.
