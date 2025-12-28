# About the upcoming Axmol v3

The v3 of Axmol Engine is still in active development, so if you need a stable release that works out of box then please use v2 versions. But if you want to play around with v3 and its new features, then this page will help you.

Roadmap: https://github.com/axmolengine/axmol/discussions/2650

***

## RHI list

- `axmol/rhi/d3d12` (since Nov 27, 2025)
- `axmol/rhi/vulkan` (since Nov, 2025)
- `axmol/rhi/d3d11` (since Aug, 2025)
- `axmol/rhi/opengl`
- `axmol/rhi/metal`

## 🎮 D3D11 / D3D12 / Vulkan in v3

- **Nov 22, 2025** — Work started on the **D3D12 backend**.  
- **Nov 13, 2025** — Work started on the **Vulkan RHI**.  
- **Aug 9, 2025** — Development of the **D3D11 backend** for Axmol began.  
  As of now, **99% of cpp-tests pass** under the new D3D11 RHI.

## Performance Tests

Test ENV:  

- OS: Windows 11 Pro 25H2 Build 26200.7309
- GPU: NVIDIA GeForce RTX 4060 Laptop
- CPU: 13th Gen Intel(R) Core(TM) i9-13900HX   2.20 GHz
- RAM: 64.0 GB (63.7 GB usable) 4800Mhz
- Axmol: release build with -O3
- Axmol: disable axmol ImGui extensions, it's create GPU buffer per-frame.
- Run Two times, use highest

### Test Results (Triangles & % Improvement vs 2.10.0 ANGLE)

#### Triangle Rendering Count at 42 FPS

| Version      | Backend              | Triangles | Δ vs 2.10.0 ANGLE | % Improvement |
|--------------|----------------------|-----------|-------------------|---------------|
| axmol-3.0.0 | Vulkan with PR #2916  | 721,021   | +97,194           | **+13.5%**    |
| axmol-3.0.0  | Vulkan               | 700,055   | +76,228           | **+12.2%**    |
| axmol-3.0.0  | D3D12                | 692,246   | +68,419           | **+11.0%**    |
| axmol-3.0.0  | D3D11                | 697,338   | +73,511           | **+11.8%**    |
| axmol-3.0.0  | ANGLE                | 618,298   | -5,529            | **-0.9%**     |
| axmol-2.10.0 | ANGLE                | 623,827   | baseline          | baseline      |

---

- axmol-2.10.0 on GLES-3.0 (ANGLE D3D11)
<img width="952" height="682" alt="image" src="https://github.com/user-attachments/assets/3eaf2082-6b09-453c-83e8-0086a4878858" />

- axmol-3.0.0 on GLES-3.0 (ANGLE D3D11)
<img width="958" height="688" alt="image" src="https://github.com/user-attachments/assets/858913d1-f9a1-4c20-b373-9a9c94482dba" />

- axmol-3.0.0 on D3D11
<img width="958" height="687" alt="image" src="https://github.com/user-attachments/assets/af9e4b3e-a39a-4843-a182-74863cdaab9e" />

- axmol-3.0.0 on Vulkan
<img width="955" height="689" alt="image" src="https://github.com/user-attachments/assets/6f7a4657-be90-4fc9-babc-94ad7a613847" />
with PR [#2916](https://github.com/axmolengine/axmol/pull/2916)
<img width="480" height="341" alt="vk-2025-12-03" src="https://github.com/user-attachments/assets/7c782eff-ca9d-4633-adbe-66fa17a8a535" />


- axmol-3.0.0 on D3D12
<img width="960" height="684" alt="image" src="https://github.com/user-attachments/assets/2ed6af06-2233-4c1e-841d-60472135da3a" />

- cocos2d-x-4.0
<img width="953" height="683" alt="image" src="https://github.com/user-attachments/assets/6368034c-6d56-4012-94c8-0b1cbbec5983" />

## FAQ for v3

#### Q. For WinUWP and Win32, how to switch the render API to D3D11/D3D12/Vulkan?      
A. By default, WinUWP & Win32 will use GLES 300 rendered by Google ANGLE, but now in Axmol v3 you can specify a new CMake option `-DAX_RENDER_API=d3d11` to force the switch of the render API from `gl` to `d3d11`. all valid RHI name for cmake option `AX_RENDER_API` are: `gl`, `d3d11`, `d3d12`, `vk`, `mtl`

- valid RHI name for Win32: `d3d12`, `d3d11`, `vk`, `gl`
- valid RHI name for WinUWP: `d3d12`, `d3d11`, `gl`
- valid RHI name for Android: `gl`, `vk`
- valid RHI name for Linux: `gl`, `vk`
- valid RHI name for iOS/macOS/tvOS: `mtl`, `gl`
