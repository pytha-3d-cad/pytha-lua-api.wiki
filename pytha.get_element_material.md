Returns the material assigned to a part.

Retrieves the classic (face-independent) material of the given part as an element handle. Returns `nil` if the part has no material assigned or the assigned material can no longer be resolved.

```lua
pytha.get_element_material(element)
```

| Parameter | Type | Description |
|---|---|---|
| `element` | `element_handle` | Handle to a part (type `"part"`). |

**Return value:**

| Type | Description |
|---|---|
| `element_handle` | An element handle of type `"material"` for the part's assigned material, or `nil` if none is assigned. |

**Notes:**

- This function returns the part's *classic* material — the single material assigned to the whole part. Per-face materials are not exposed.
- The returned handle can be passed directly to [`set_element_attributes`](pytha.set_element_attributes), [`get_element_attribute`](pytha.get_element_attribute), or [`set_element_name`](pytha.set_element_name).

**Example:**

Read the material of a selected part and print its name:

```lua
local sel = pyux.select_part(false)
if sel then
    local mat = pytha.get_element_material(sel[1])
    if mat then
        print("Material:", pytha.get_element_attribute(mat, "name"))
    else
        print("No material assigned.")
    end
end
```

Copy the material from one part to another:

```lua
local src, dst = parts[1], parts[2]
local mat = pytha.get_element_material(src)
if mat then
    pytha.set_element_material(dst, mat)
end
```

### Version Support:

Minimum PYTHA Version: **V27**

**See also:**

[pytha](pytha), [element handles](pytha-Element-Handles), [set_element_material](pytha.set_element_material), [create_material](pytha.create_material), [find_material](pytha.find_material), [get_element_attribute](pytha.get_element_attribute)
