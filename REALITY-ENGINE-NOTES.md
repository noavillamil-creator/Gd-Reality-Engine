# Reality Engine v0.5.0 notes

- New editor shortcut: ENGINE (below the existing 3D shortcut).
- Runs a live, full-screen 3D viewport overlay in the editor.
- The viewport uses the imported OBJ if one has been loaded in the 3D preview, otherwise the built-in cube.
- Camera controls: W/S forward/back, A/D strafe, Q/E vertical, arrows look, R reset, Escape close.
- The view recalculates the camera transform and 3D-to-2D projection every frame; it does not use flipbook frames or exported GD trigger poses.
- Depth is currently handled by sorting individual triangles back-to-front. This is a prototype, not a Z-buffer; intersecting meshes may render incorrectly.
- Existing editor preview and both vanilla-compatible bake modes are preserved.
- Not yet playable as a standalone normal GD level; this mode currently requires Geode.
