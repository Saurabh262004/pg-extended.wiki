# `DynamicValue`

`DynamicValue` is used to track values from almost all the sources and store them in the `.value` property.

<hr style="height:1px; border:none;"/>

## 1. Initialization : `ref, lookup, args, percent`

- ### `ref`

Type : `int | float | dict | AnyObject | CallableLike | str | DynamicValue | AnimatedValue`

references for custom types:
- [AnyObject](https://github.com/Saurabh262004/pg-extended/wiki/AnyObject)
- [CallableLike](https://github.com/Saurabh262004/pg-extended/wiki/CallableLike)

Description :  
- This is the object (reference) that is tracked to resolve the dynamic value.

---

- ### `lookup`

Type : `str`

Description :  
- If this value is provided and the reference could not be identified as any other type than: `AnyObject`, it is assumed that the provided reference is an object with attributes.
- `lookup` is then used to get the attribute value for that object.
- If the reference is identified as a `dict`, this value is used as a key for the reference.

---

- ### `args`

Type : `dict[str, Any]`

Description :  
- If the reference is a `CallableLike`, these arguments are passed to the callable if provided.

---

- ### `percent`

Type : `int | float`

Description :  
- If provided, takes that much percent value o the retried value.

---

## 2. Attributes

- ### `.reference` :

Description :
- Stores the reference to resolve the value from, `ref` parameter from initialization.

---

- ### `.lookup` :

Description :
- Stores the lookup value to look for class attributes, `lookup` parameter from initialization.

---

- ### `.args` :

Description :
- Stores the arguments for callable, `args` parameter from initialization.

---

- ### `percent` :

Description :`
- Stores the percent value to get of the resolved value from the reference, `percent` parameter from initialization.

---

- ### `value` :

Type : `Any`

Description :
- Stores the resolved value from the reference.

---

- ### `resolveValue` :

Type : `CallableLike`

Description :  
- Stores the assigned method for resolving value from the reference.  
- It is can be used externally to quickly resolve the dynamic value.

---

## 3. Methods

- ### `_IFPer()`

Parameters : None

Return Type : `None`

Description :
- Used to get n% value from the reference if the reference is either `int` or `float` and the `percent` parameter is provided.
- Example : if `ref=50`, `percent=25` : `.value` resolves to `12.5`.

---

- ### `_dictLookup()`

Parameters : None

Return Type : `None`

Description :
- Used to get value by key if the reference is a `dict` and the `lookup` parameter is provided.
- Example : if `ref={'val': 50}`, `lookup='val'` : `.value` resolves to `50`.

---

- ### `_dictLookupPer()`

Parameters : None

Return Type : `None`

Description :
- Used to get n% values from the reference value if the reference is a `dict`, `lookup` is provided, and `percent` is provided.
- Example : if `ref={'val': 50}`, `lookup='val'`, `percent=50` : `.value` resolves to `25`.

---

- ### `_CV()`

Parameters : None

Return Type : `None`

Description :
- Used to get value from another `DynamicValue` or `AnimatedValue`.
- It first resolves reference's value, then get's it's own value from it.
- Example : if `ref=DynamicValue(100, percent=25)` : `.value` resolves to `25`.

---

- ### `_CVPer()`

Parameters : None

Return Type : `None`

Description :
- Used to get n% value from another `DynamicValue` or `AnimatedValue`.
- It first resolves reference's value, then get's the provided percentn value from the `reference.value`.
- Example : if `ref=DynamicValue(100, percent=25)`, `percent=50` : `.value` resolves to `12.5`.

---

- ### `_call()`

Parameters : None

Return Type : `None`

Description :
- Just calls the reference if it's a `CallableLike` without passing any arguments and assigns the returned value to `.value`
- Example : if `ref=lambda: 10 + 10` : `.value` resolves to `20`.

---

- ### `_callPer()`

Parameters : None

Return Type : `None`

Description :
- Calls the reference if it's a `CallableLike` without passing any arguments and get's n% from the returned value.
- Example : if `ref=lambda: 10 + 10`, `percent=10` : `.value` resolves to 2

---

## 4. Usage / Examples

