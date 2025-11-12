# AnimatedValue

> Animates between multiple [`DynamicValue`](DynamicValue) instances over time with support for easing, repetition, alternation, and custom interpolation.

Tracks and interpolates a list of values dynamically over a specified duration.

---

## Table of Contents
- [Initialization](#1-initialization)
- [Attributes](#2-attributes)
- [Interpolation Types](#3-interpolation-types)
- [Methods](#4-methods)
- [Examples](#5-examples)
- [Related](#6-related)

---

## 1. Initialization

```python
AnimatedValue(
  values: list[DynamicValue | AnimatedValue | int | float] | tuple[DynamicValue | AnimatedValue | int | float],
  duration: float,
  defaultPos: str = 'start',
  interpolation: str = 'linear',
  callback: callable = None,
  customInterpolation: callable = None
)
```

| Parameter | Type | Description |
|------------|------|-------------|
| `values` | `list[DynamicValue \| AnimatedValue \| int \| float] \| tuple[DynamicValue \| AnimatedValue \| int \| float]` | `list` or `tuple` of values to animate between (must have ≥ 2). |
| `duration` | `float` | Duration of animation in milliseconds. |
| `defaultPos` | `'start' \| 'end'` | Resting position before first trigger. |
| `interpolation` | `'linear' \| 'easeIn' \| 'easeOut' \| 'easeInOut' \| 'custom'` | Interpolation type used between key values. |
| `callback` | `callable` | Optional callback executed when animation completes. |
| `customInterpolation` | `callable` | Custom easing function (required if `interpolation='custom'`). |

---

## 2. Attributes

| Attribute | Description |
|------------|--------------|
| `.values` | List of [`DynamicValue`](DynamicValue) / `AnimatedValue` or numbers being animated. |
| `rawValues` | List of raw `int` / `float` values stored for interpolation. |
| `.duration` | Total animation duration (ms). |
| `.interpolation` | Type of easing used. |
| `.interpolationStep` | Method reference to the current easing function. |
| `.callback` | Optional callback executed when animation completes. |
| `.value` | The current interpolated numeric value. |
| `.animStart` | Timestamp (ms) when the animation started. |
| `.reverse` | Whether animation is playing in reverse. |
| `.repeats` | Number of repeats (`0` = no repeat, `-1` = infinite). |
| `.alternate` | Whether to alternate direction after each repeat. |
| `.hasPlayedOnce` | Tracks if animation has run at least once. |
| `.delay` | Delay (ms) before starting interpolation. |

---

## 3. Interpolation Types

| Type | Description | Formula |
|------|--------------|----------|
| `linear` | Uniform change over time. | `start + (end - start) * t` |
| `easeIn` | Slow start, fast finish. | `t²` |
| `easeOut` | Fast start, slow finish. | `1 - (1 - t)²` |
| `easeInOut` | Smooth acceleration/deceleration. | `t³ * (t * (t * 6 - 15) + 10)` |
| `custom` | Custom easing via user-provided function. | user-defined |

Each easing function clamps `t` between 0–1 and returns an interpolated value between `start` and `end`.

---

## 4. Methods

| Method | Purpose |
|---------|----------|
| `linear(start, end, t)` | Linear interpolation. |
| `easeIn(start, end, t)` | Ease-in interpolation. |
| `easeOut(start, end, t)` | Ease-out interpolation. |
| `easeInOut(start, end, t)` | Smoothstep-like cubic easing. |
| `updateValues()` | Creates a list of int / float values to interpolate between. |
| `interpolate(t)` | Computes and stores interpolated value at normalized time `t`. |
| `resolveValue()` | Calculates normalized time `t`, handles direction, advances the animation. |
| `finishAnim()` | Handles animation ends, repeats, and callbacks |
| `updateRestingPos()` | Determines resting position when animation is idle. |
| `trigger(reverse=False, repeats=0, alternate=False, delay=0)` | Starts or restarts the animation. |
| `terminate()` | Immediately stops the animation and sets final resting position. |

---

## 5. Examples

```python
from pg_extended.Core.DynamicValue import DynamicValue
from pg_extended.Core.AnimatedValue import AnimatedValue
import time

# Two static values to interpolate between
v1 = DynamicValue(0)
v2 = DynamicValue(100)

# Create a linear animation over 2 seconds
anim = AnimatedValue([v1, v2], duration=2000, interpolation='linear')

# Start the animation
anim.trigger()

# Simulate an update loop
while anim.animStart is not None:
    anim.resolveValue()
    print(round(anim.value, 2))
    time.sleep(0.1)
```

### Example : Ease Out Animation

```python
anim = AnimatedValue([DynamicValue(0), DynamicValue(300)], duration=1500, interpolation='easeOut')
anim.trigger()
```

### Example : Alternating Infinite Animation

```python
anim = AnimatedValue([DynamicValue(0), DynamicValue(100)], duration=1000)
anim.trigger(alternate=True, repeats=-1)
```

### Example : Custom Interpolation

```python
def bounceEase(start, end, t):
    # A simple bounce effect
    return start + (end - start) * abs((t * 2 % 2) - 1)

anim = AnimatedValue(
    [DynamicValue(0), DynamicValue(1)],
    duration=1000,
    interpolation='custom',
    customInterpolation=bounceEase
)

anim.trigger()
```

---

## 6. Related

- [DynamicValue](DynamicValue)
- [Types](Types)
