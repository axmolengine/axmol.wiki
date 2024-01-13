# Migration guide

If you are include engine headers not only cocos2d.h/axmol.h, then you should read this guide for quick fix your header includes of your project sources.

1. Clone https://github.com/axmolengine/axmol-migrate
2. Go to folder `axmol-migrate` and run `pwsh ./build.ps1 -xb "'--config', 'Release'"`
3. Use `axmol-migrate` to migrate your project sources folder
`./build_x64/bin/Release/axmol-migrate source --fuzzy --source-dir path/to/your/project/sources/folder`

## Notes

The command line `axmol-migrate.exe` can fix 99% (or 100% for some projects) of your includes. After executing it, you can manually fix any compile error.
The `axmol-migrate` can compile on Windows, MacOS and Linux.


# Renamed Types

## Classes & Structs

- RngSeed => FastRNG UNDER math/FastRNG.h
- Sprite3D => MeshRenderer UNDER 3d/CCMeshRenderer.h
- Sprite3DMaterial => MeshMaterial UNDER 3d/CCMeshMaterial.h
- Functions & Methods
- Director::isDisplayStats() => Director::isStatsDisplay() UNDER base/CCDirector.h