---

### 🎯 Recommended `outlineSize` Range for SDF Rendering (Axmol Engine)

| Use Case                          | Suggested Maximum Range | Notes |
|-----------------------------------|--------------------------|-------|
| UI text rendering                 | 0.5 – 3.0                | Keeps edges sharp; ideal for buttons, labels, and high-DPI interfaces |
| Headings or large fonts           | 3.0 – 6.0                | Allows thicker outlines; ensure SDF texture resolution is sufficient |
| Special effects (e.g. glow, stroke, shadow) | 6.0 – 12.0       | Good for visual effects; may require shader tuning |
| Experimental or extreme effects   | >12.0 (use cautiously)   | May cause distortion or performance issues; use in controlled scenarios |

---

### ⚠️ Key Considerations

- **Engine default spread**: Axmol defines `spread = 6.0` in `FontFreeType.cpp`, which limits usable `outlineSize` to approximately ≤6.0.  
  To support thicker outlines:
  - Modify `FontFreeType.cpp` to increase `spread` (recommended: `12.0 – 16.0`)
  - Synchronize the same value in `label_distanceOutline.glsl` to ensure shader consistency

- **SDF texture resolution**: Larger `outlineSize` values may exceed the precision of the SDF texture, leading to blurry or distorted edges.

- **Font size**: Applying a large outline to small fonts can cause the outline to overwhelm the glyphs and reduce legibility.

- **Performance impact**: Bigger outlines increase fragment shader workload, especially when rendering lots of text.

- **Font spacing compatibility**: Fonts with tight horizontal spacing may suffer from character overlap when using thicker outlines.  
  Use the following API to increase spacing:
  ```cpp
  label->setAdditionalKerning(float spacing);

---

### ✅ Practical Tips

- Start with `outlineSize = 1.0` and gradually increase based on visual clarity and performance.
- Use debug mode to visualize SDF distance fields and validate outline boundaries.
- Maintain a mapping table between FreeType `spread` and safe `outlineSize` ranges:

| FreeType spread | Recommended `outlineSize` Range |
|------------------|-------------------------------|
| 6                | 0.5 – 3.0                     |
| 12               | 1.0 – 6.0                     |
| 16               | 2.0 – 8.0                     |
