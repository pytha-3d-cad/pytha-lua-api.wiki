Opens the material selector and returns a handle to a material.

```lua
pytha.select_material([old_material]) 
```

Parameter | Type | Description
---|---|---
`old_material` | `material_handle` | Optional: handle to a material

### Return value
Type | Description
---|---
`material_handle` | The new material handle

By passing `old_material` to the function, the material picker will open the material file of `old_material` as the search location.

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles), [set_element_material](pytha.set_element_material)
