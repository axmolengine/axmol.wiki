# PR 3208 Migration Guide

This guide explains how to update user code for the RenderTexture and camera-rendering changes in PR 3208.

## 1. RenderTexture::create now expects texture pixels

### What changed

`RenderTexture::create(...)` now treats the size you pass in as the physical texture size.

Before this PR, `RenderTexture` internally multiplied the requested size by the content scale factor. That hidden scaling is removed.

### Old code

```cpp
auto rt = RenderTexture::create(width, height,
                                PixelFormat::RGBA8,
                                PixelFormat::D24S8);
```

If `width` and `height` were canvas-coordinate sizes, this used to create a higher-resolution texture on high-DPI displays.

### New code

Convert explicitly when the size is in canvas coordinates:

```cpp
auto director = Director::getInstance();
auto textureSize = director->canvasToPixels(Size(width, height));

auto rt = RenderTexture::create(textureSize,
                                PixelFormat::RGBA8,
                                PixelFormat::D24S8);
```

When the size is already physical texture pixels, pass it directly:

```cpp
auto rt = RenderTexture::create(textureSize,
                                PixelFormat::RGBA8,
                                PixelFormat::D24S8);
```

## 2. Decide which size space you are using

The most important migration step is to decide what your size means.

### Canvas-coordinate size

Use this for scene-sized content, UI capture, or anything that should match Axmol's canvas coordinate system.

```cpp
Size captureSize = node->getContentSize();
Size textureSize = Director::getInstance()->canvasToPixels(captureSize);

auto rt = RenderTexture::create(textureSize,
                                PixelFormat::RGBA8,
                                PixelFormat::D24S8);
```

### Physical texture size

Use this when you are allocating a render target for a known GPU texture size, post-processing pass, shadow map, VR eye texture, or manually scaled offscreen pass.

```cpp
Size textureSize(2048, 1024);

auto rt = RenderTexture::create(textureSize,
                                PixelFormat::RGBA8,
                                PixelFormat::D24S8);
```

## 3. Use createForCanvas for canvas-coordinate sizes

This PR provides `RenderTexture::createForCanvas(...)` as the convenience API for canvas-coordinate sizes. Use it when the input size is measured in canvas coordinates and should be converted to physical texture pixels automatically.

```cpp
auto rt = RenderTexture::createForCanvas(canvasSize,
                                         PixelFormat::RGBA8,
                                         PixelFormat::D24S8);
```

The semantics are:

```cpp
RenderTexture::createForCanvas(size, ...)
```

The input size is measured in canvas coordinates and is converted internally with `Director::canvasToPixels()`.

Use `create(...)` when the input size is already physical texture pixels.

## 4. Update texture-size API usage

Prefer the newer explicit texture-size APIs.

### Replace width and height calls

```cpp
texture->getPixelsWide()
```

with:

```cpp
texture->getWidth()
```

and:

```cpp
texture->getPixelsHigh()
```

with:

```cpp
texture->getHeight()
```

### Replace pixel content-size calls

```cpp
texture->getContentSizeInPixels()
```

with:

```cpp
texture->getPixelSize()
```

This avoids confusing texture pixel size with node content size.

## 5. Rendering code should use the visiting camera

Custom rendering code that used the global projection matrix should be updated.

### Old code

```cpp
const auto& projection = Director::getInstance()->getMatrix(MATRIX_STACK_TYPE::MATRIX_STACK_PROJECTION);
Mat4 mvp = projection * transform;
```

### New code

```cpp
const auto& viewProjection = Camera::getVisitingViewProjectionMatrix();
Mat4 mvp = viewProjection * transform;
```

This makes custom draw code respect the active visiting camera, including offscreen rendering, Grid rendering, and VR rendering paths.

## 6. Do not rely on Director matrix stack push/pop in visit()

If custom nodes still push or pop `MATRIX_STACK_MODELVIEW` inside `visit()`, consider migrating them to the standard Axmol node transform path.

Recommended pattern:

```cpp
uint32_t flags = processParentFlags(parentTransform, parentFlags);

if (flags & FLAGS_TRANSFORM_DIRTY)
    _modelViewTransform = transform(parentTransform);

draw(renderer, _modelViewTransform, flags);
```

Then use `Camera::getVisitingViewProjectionMatrix()` in the draw path.

## 7. RenderTexturePass is the new explicit offscreen pass controller

New offscreen rendering code should use `RenderTexturePass` to bracket rendering into a `RenderTexture`.

Example:

```cpp
auto rt = RenderTexture::create(textureSize,
                                PixelFormat::RGBA8,
                                PixelFormat::D24S8);

auto pass = RenderTexturePass::obtain(rt);
pass->setViewport({0, 0, textureSize.width, textureSize.height});
pass->begin();
pass->clear(ClearFlag::COLOR | ClearFlag::DEPTH, Color::BLACK);

node->visit(renderer, Mat4::identity, 0);

pass->end();
renderer->render();
```

## 8. High-DPI screenshots and captures

If a screenshot should match canvas density, convert the capture area explicitly.

```cpp
auto director = Director::getInstance();
Size canvasSize = director->getCanvasSize();
Size textureSize = director->canvasToPixels(canvasSize);

auto rt = RenderTexture::create(textureSize,
                                PixelFormat::RGBA8,
                                PixelFormat::D24S8);
```

If you intentionally want a lower-resolution capture, pass a smaller physical texture size directly.

## 9. VR render scale

Generic VR rendering can use a render scale independent from the final viewport size.

```cpp
vrRenderer->setRenderScale(2.0f);
```

The final VR output remains in the render view viewport, while the offscreen side-by-side render texture is allocated at a higher resolution.

This improves distortion sampling quality at the cost of GPU memory and fill rate.

## 10. Migration checklist

- [ ] Audit every `RenderTexture::create(...)` call.
- [ ] Decide whether each size is in canvas coordinates or physical texture pixels.
- [ ] Use `RenderTexture::createForCanvas(...)` where the input size is in canvas coordinates.
- [ ] Use `Director::canvasToPixels(...)` plus `RenderTexture::create(...)` only when explicit manual conversion is preferred.
- [ ] Replace `getPixelsWide()` with `getWidth()`.
- [ ] Replace `getPixelsHigh()` with `getHeight()`.
- [ ] Replace `getContentSizeInPixels()` with `getPixelSize()`.
- [ ] Replace custom draw usage of `Director` projection matrix with `Camera::getVisitingViewProjectionMatrix()`.
- [ ] Test `ScrollView`, `ClippingNode`, Grid actions, labels, particles, and RenderTexture screenshots on high-DPI displays.
- [ ] Test window resize and resolution-policy changes.
