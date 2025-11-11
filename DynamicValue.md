# DynamicValue

> A dynamic value resolver for flexible data references, percentages, and callable sources.

Tracks and resolves values dynamically from various sources into `.value`.

---

## Table of Contents
- [Initialization](#1-initialization)
- [Attributes](#2-attributes)
- [Methods](#3-methods)
- [Examples](#4-examples)
- [Related](#5-related)

---

## 1. Initialization

```python
DynamicValue(ref, lookup=None, args=None, percent=None)
```

| Param | Type | Description |
|-------|------|-------------|
| `ref` | `int \| float \| dict \| AnyObject \| CallableLike \| str \| DynamicValue \| AnimatedValue` | The source to track. |
| `lookup` | `str` | Used as key (for `dict`) or attribute name (for objects). |
| `args` | `dict[str, Any]` | Arguments passed if `ref` is callable. |
| `percent` | `int \| float` | Percentage of the resolved value. |

---

## 2. Attributes

| Attribute | Description |
|------------|--------------|
| `.reference` | Original reference (`ref`). |
| `.lookup` | Lookup key or attribute name. |
| `.args` | Callable arguments. |
| `.percent` | Percent modifier. |
| `.value` | Final resolved value. |
| `.resolveValue` | Method used to resolve `.value`. |

---

## 3. Methods

| Method | Description |
|---------|----------|
| `_IFPer()` | Gets % of numeric ref. |
| `_dictLookup()` | Gets value by key. |
| `_dictLookupPer()` | Gets % of dict value. |
| `_CV()` | Resolves from another `DynamicValue` / `AnimatedValue`. |
| `_CVPer()` | Gets % of another dynamic value. |
| `_call()` | Calls a callable ref. |
| `_callPer()` | Gets % of callable result. |
| `_callArgs()` | Calls the reference with keyword arguments (args) and stores the result. |
| `_callArgsPer()` | Gets a percentage of a callable’s result when called with arguments. |
| `_objLookup()` | Looks up an attribute (`lookup`) from an object reference. |
| `_objLookupPer()` | Gets a percentage of an object’s attribute value. |
| `_direct()` | Directly assigns the reference itself as the value. |
| `assignResolveMethod()` | Determines which `_resolve` method to use based on the type and properties of the reference |

---

## 4. Examples

```python

# _IFPer
DynamicValue(200, percent=50).value
# -> 100

# _dictLookup
DynamicValue({'a': 200}, 'a').value
# -> 200

# _dictLookupPer
DynamicValue({'a': 200}, 'a', percent=50).value
# -> 100

# _CV
DynamicValue(DynamicValue({'a': 200}, 'a')).value
# -> 200

# _CVPer
DynamicValue(DynamicValue({'a': 200}, 'a'), percent=50).value
# -> 100

# _call
DynamicValue(lambda: 200 + 200).value
# -> 400

# _callPer
DynamicValue(lambda: 200 + 200, percent=50).value
# -> 200

# _callArgs
DynamicValue(lambda a: a + a, args={'a': 200}).value
# -> 400

# _callArgsPer
DynamicValue(lambda a: a + a, args={'a': 200}, percent=50).value
# -> 200


# _objLookup
class MyClass:
  def __init__(self):
    self.a = 200

DynamicValue(MyClass(), 'a').value
# -> 200

# _objLookupPer
DynamicValue(MyClass(), 'a', percent=50).value
# -> 100

# _direct
DynamicValue(200).value
# -> 200

```

---

## 5. Related

- [AnimatedValues](../AnimatedValues)
- [pg_extended.Types](../Types)

