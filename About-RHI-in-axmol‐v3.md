## RHI list

- axmol/rhi/d3d11
- axmol/rhi/opengl
- axmol/rhi/metal

## d3d11 in v3

As of Aug.9, 2025, I began developing the D3D11 backend for Axmol. The result: 99% of cpp-tests now pass under the new D3D11 RHI.

## FAQ v3

### How to switch render api to d3d11 for winuwp & win32?
A. By default, winuwp & win32 will use GLES 300 vendered by Google ANGLE, now in axmol-v3, you can specify a new cmake option `-DAX_RENDER_API=d3d`
to forcing switch render api to `d3d11` insetad `opengl`
