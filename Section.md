# Section

> Rectangular UI element with dynamic positioning and size.

A basic building block for more advanced UI elements.

---

## Contents
- [Initialization](#1-initialization)
- [Attributes](#2-attributes)
- [Methods](#3-methods)
- [Background Size Types](#4-background-size-types)
- [Examples](#5-examples)
- [Related](#6-related)

---

## 1. Initialization

```python
Section(
  dimensions: dict[str, DynamicValue],
  background: Background,
  borderRadius: float | None = 0,
  backgroundSizeType: str | None = 'fit',
  backgroundPosition: str | None = 'center',
  backgroundSizePercent: int | None = 100
)
```

| Param | Type | Description |
|--------|--------|-------------|
| `dimensions` | `dict[str, DynamicValue]` | Must contain `x`, `y`, `width`, `height`. Each resolves dynamically. |
| `background` | `Background (pg.Surface \| pg.Color)` | Image or color to draw behind the section. |
| `borderRadius` | `float \| None` | Applies rounded corners if > 0. |
| `backgroundSizeType` | `"fit" \| "fill" \| "squish" \| "none"` | Controls how the background image is scaled. |
| `backgroundPosition` | `str` | Positioning keyword like `"center"`, `"top-left"`, `"bottom-right"`, etc. |
| `backgroundSizePercent` | `int` | Percentage scale modifier applied during image resizing. |

---

## 2. Attributes

| Attribute | Description |
|------------|-------------|
| `.dimensions` | The 4 `DynamicValue` objects (`x`, `y`, `width`, `height`). |
| `.background` | Image (`pg.Surface`) or color (`pg.Color`). |
| `.rect` | `pg.Rect` representing the rendered area. |
| `.x`, `.y` | Final resolved coordinates. |
| `.width`, `.height` | Final resolved size values. |
| `.drawImage` | Processed / scaled background image ready for drawing. |
| `.borderRadius` | Applied rounding radius. |
| `.backgroundSizeType` | Scaling rule. |
| `.backgroundSizePercent` | Resize percentage. |
| `.backgroundPosition` | Placement rule for background image. |
| `.backgroundOffset` | Manual pixel offset `[x, y]`. |
| `.backgroundSmoothScale` | Whether smoothing is applied during scaling. |
| `.active` | Enables/disables everything. |
| `.activeDraw` | Enables/disables drawing. |
| `.activeUpdate` | Enables/disables value updates. |
| `.lazyUpdate` | System hint for avoiding redundant updates. |
| `.lazyUpdateOverride` | Bypass `lazyUpdate` when needed. |

---

## 3. Methods

### `update()`
Resolves all dynamic dimensions, updates internal `.rect`, rescales background images, applies rounding, and computes final draw positions.

### `draw(surface)`
Draws the section onto the given Pygame surface.

---

## 4. Background Size Types

| Type | Behavior |
|--------|-----------|
| `"fit"` | Preserve aspect ratio; fits inside the section. |
| `"fill"` | Preserve aspect ratio; fills the entire section; may crop. |
| `"squish"` | Stretches to exact width/height; ignores aspect ratio. |
| `"none"` | No resizing; uses original image unless `backgroundSizePercent != 100`. |

---

## 5. Examples

### Basic section

```python
import pygame as pg
from pg_extended.Core import DynamicValue as DV
from pg_extended.UI.Elements import Section

# pygame is initialized by pg_extended

# create a pygame window
window = pg.display.set_mode((500, 500), pg.RESIZABLE)

clock = pg.time.Clock()

# a dynamic section with half the width and height of the window at the center
demoSec = Section(
  {
    'x': DV(window.get_width, percent=25),
    'y': DV(window.get_height, percent=25),
    'width': DV(window.get_width, percent=50),
    'height': DV(window.get_height, percent=50)
  }, pg.Color(255, 0, 0)
)

running = True
while running:
  for event in pg.event.get():
    if event.type == pg.QUIT:
      running = False

  window.fill((0, 0, 0))

  demoSec.update()

  demoSec.draw(window)

  pg.display.flip()
  clock.tick(60)

pg.quit()
```

---

## 6. Related

- [DynamicValue](DynamicValue)
- [AnimatedValue](AnimatedValue)
- [ImgManipulation](ImgManipulation)
- [Types](Types)
