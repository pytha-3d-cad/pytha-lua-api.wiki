Hides or shows parts.

```lua
pyview.set_parts_visible(elements, visible)
```

Parameter | Type | Description
---|---|---
`elements` | `element_handle` or `{element_handle, ...}` | A single [element handle](pytha-Element-Handles) or a table of them. Groups are resolved to their parts.
`visible` | `boolean` | `true` shows the parts, `false` hides them.

### Return value

None

### Example:

```lua
local doors = {}
for part in pytha.enumerate_parts() do
    if pytha.get_element_attribute(part, "name") == "Door" then
        table.insert(doors, part)
    end
end
pyview.set_parts_visible(doors, false)
```

### Remarks:

- Hidden parts remain in the model; only their display is switched off.
- [`pyview.set_all_parts_visible`](pyview.set_all_parts_visible) shows all hidden parts again.

### Version Support:

Minimum PYTHA Version: **V27**

### See also:

[pyview](pyview), [pyview.set_all_parts_visible](pyview.set_all_parts_visible), [pyview.highlight_elements](pyview.highlight_elements), [element handles](pytha-Element-Handles)
