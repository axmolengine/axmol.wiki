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

UPDATED on: `Dec 28, 2025`

#### Triangle Rendering Count at 42 FPS

| Version      | Backend              | Triangles | Δ vs cocos2d-4.0 | % vs cocos2d-4.0 |
|--------------|----------------------|-----------|------------------|------------------|
| axmol-3.0.0  | Vulkan               | 722,209   | +163,867         | **+29.4%**       |
| axmol-3.0.0  | D3D12                | 719,796   | +161,454         | **+28.9%**       |
| axmol-3.0.0  | D3D11                | 730,056   | +171,714         | **+30.7%**       |
| axmol-3.0.0  | ANGLE                | 621,642   | +63,300          | **+11.3%**       |
| axmol-2.10.0 | ANGLE                | 623,827   | +65,485          | **+11.7%**       |
| cocos2d-x-4.0| ANGLE                | 558,342   | baseline         | baseline         |

---

- axmol-2.10.0 on GLES-3.0 (ANGLE D3D11)
<img width="480" height="341" alt="image" src="https://github.com/user-attachments/assets/3eaf2082-6b09-453c-83e8-0086a4878858" />

- axmol-3.0.0 on GLES-3.0 (ANGLE D3D11)
<img width="480" height="341" alt="image" src="https://github.com/user-attachments/assets/6effe70f-d6a7-48af-a387-279e07f45c05" />

- axmol-3.0.0 on D3D11
<img width="480" height="341" alt="image" src="https://github.com/user-attachments/assets/47284b03-042c-4087-9f06-6bf9ae1b689a" />

- axmol-3.0.0 on Vulkan
<img width="480" height="341" alt="image" src="https://github.com/user-attachments/assets/4d27129a-2272-43da-8a66-c16ac68023bf" />

- axmol-3.0.0 on D3D12
<img width="480" height="341" alt="image" src="https://github.com/user-attachments/assets/fd066c53-8257-4438-b966-f9ea2ed7b379" />

- cocos2d-x-4.0
<img width="480" height="341" alt="image" src="https://github.com/user-attachments/assets/6368034c-6d56-4012-94c8-0b1cbbec5983" />

## FAQ for v3

#### Q. For WinUWP and Win32, how to switch the render API to D3D11/D3D12/Vulkan?      
A. By default, WinUWP & Win32 will use GLES 300 rendered by Google ANGLE, but now in Axmol v3 you can specify a new CMake option `-DAX_RENDER_API=d3d11` to force the switch of the render API from `gl` to `d3d11`. all valid RHI name for cmake option `AX_RENDER_API` are: `gl`, `d3d11`, `d3d12`, `vk`, `mtl`

- valid RHI name for Win32: `d3d12`, `d3d11`, `vk`, `gl`
- valid RHI name for WinUWP: `d3d12`, `d3d11`, `gl`
- valid RHI name for Android: `gl`, `vk`
- valid RHI name for Linux: `gl`, `vk`
- valid RHI name for iOS/macOS/tvOS: `mtl`, `gl`
