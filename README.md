# GD Reality Engine v0.5.0 — Prototype

A Geode mod for Geometry Dash 2.2091 / Geode SDK 6.0.0. This release adds a live, camera-controlled 3D viewport while preserving the original OBJ preview and both level-baking paths.

## New: Reality Engine viewport

In the editor, press the new **ENGINE** button below the existing **3D** button. This opens a full-screen live 3D scene using the currently imported OBJ model, or the built-in cube when no OBJ is loaded.

### Controls

- **W / S** — move forward / backward
- **A / D** — strafe left / right
- **Q / E** — move down / up
- **Arrow keys** — look around
- **R** — reset camera
- **Escape** or **EXIT ENGINE** — close the viewport

The viewport recomputes camera-space projection and redraws the mesh triangles every frame. It is not a baked animation. The current prototype uses far-to-near triangle sorting (painter's algorithm), with hard-edge outlines, which works for the included cube and simple convex scenes; it does not yet have a per-pixel Z-buffer, near-plane polygon clipping, mouse-look, textures, or lighting controls. Intersecting/concave meshes may show incorrect overlap until the Z-buffer stage is implemented.

This is an editor overlay powered by Geode. It is **not yet a playable 3D mode inside a normal GD level**, and it does not export the live renderer as vanilla GD objects. That is a separate future milestone.

## Preserved features

- Wavefront OBJ import and model preview.
- OBJ parser, mesh shading, face colours and outlines.
- Default **BAKE 3D RIG** output: reusable baseplates driven by ordinary GD Move / Rotate / Scale / Spawn triggers.
- Legacy 32×32 raster flipbook baker, enabled by the **Legacy raster flipbook bake** setting.
- Existing generated GD objects/triggers remain vanilla-compatible and do not require Geode at playback time.

The bake engine remains a sampled export path; it is not connected to the live viewport camera.

## Build on Windows

Requirements:

- Geode CLI
- Geode SDK 6.0.0 for Geometry Dash 2.2091
- CMake 3.29+, Ninja, LLVM/Clang
- Visual Studio C++ workload and Windows SDK

Use the same Windows build setup as v0.4.0:

```bat
set "GEODE_SDK=C:\GeodeSDK"
set "PATH=C:\Program Files\LLVM\bin;%PATH%"
cd /d "C:\path\to\GD-Reality-Engine-v0.5.0"
geode build --ninja
```

Or run `build.bat` from a Visual Studio Developer Command Prompt.

## Important status

This is a first live-renderer prototype, not a finished general-purpose 3D engine. The current renderer is a 2D Cocos draw-node pipeline driven by 3D camera math. It is intentionally implemented incrementally so camera controls, projection, model rendering, and depth handling can be tested separately before adding a proper Z-buffer, model transforms, materials, textures, and scene editing.
