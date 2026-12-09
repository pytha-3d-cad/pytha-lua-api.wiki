Highlights parts in the graphics.

```lua
pyview.highlight_elements(elements)
```

Parameter | Type | Description
---|---|---
`elements` | `element_handle` or `{element_handle, ...}` | A single [element handle](pytha-Element-Handles) or a table of them. Groups are resolved to their parts.

### Return value

None

### Example:

```lua
local part = pytha.create_block(600, 400, 20)
pyview.highlight_elements(part)
-- ...
pyview.clear_highlights()
```

### Remarks:

- The highlight only changes the display; it does not select the parts.
- [`pyview.clear_highlights`](pyview.clear_highlights) removes all highlights.

### Version Support:

Minimum PYTHA Version: **V27**

### See also:

[pyview](pyview), [pyview.clear_highlights](pyview.clear_highlights), [pyview.set_parts_visible](pyview.set_parts_visible), [element handles](pytha-Element-Handles)
