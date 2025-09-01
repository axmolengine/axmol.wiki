## RHI list

- axmol/rhi/d3d11
- axmol/rhi/opengl
- axmol/rhi/metal

## d3d11 in v3

As of Aug.9, 2025, I began developing the D3D11 backend for Axmol. The result: 99% of cpp-tests now pass under the new D3D11 RHI.

## Performance Tests

### Test ENV:
- OS: Windows 11 Pro 24H2 Build 26100.4061
- GPU: NVIDIA GeForce RTX 4060 Laptop
- CPU: 13th Gen Intel(R) Core(TM) i9-13900HX   2.20 GHz
- RAM: 64.0 GB (63.7 GB usable) 4800Mhz

### Test Results

1. axmol-2.8.0 GLES-3.0 on ANGLE d3d11  

- triangles: `568871`
<img width="485" height="353" alt="axmol-2 8 0-gles3-on-angle" src="https://github.com/user-attachments/assets/25ffa02c-2427-4b9e-b9fc-b4a2fe88e0b7" />

2. axmol-3.0.0 GLES-3.0 on ANGLE d3d11

- triangles: `547362`
<img width="483" height="353" alt="axmol-3 0 0-gles3-on-angle" src="https://github.com/user-attachments/assets/c8933c14-dc0c-4a14-a9c1-4422b69c9548" />

3. axmol-3.0.0 on d3d11 directly  

- triangles: `621792` 
<img width="488" height="346" alt="axmol-3 0-d3d11" src="https://github.com/user-attachments/assets/8046e04a-cd3d-4e02-bfe4-66244c21c98b" />

## FAQ v3

### How to switch render api to d3d11 for winuwp & win32?
A. By default, winuwp & win32 will use GLES 300 vendered by Google ANGLE, now in axmol-v3, you can specify a new cmake option `-DAX_RENDER_API=d3d`
to forcing switch render api to `d3d11` insetad `opengl`
