Renders the front, side, top and axo view of the model to PNG images in memory.

```lua
pyview.snapshot_overview([max_long_edge])
```

Parameter | Type | Description
---|---|---
`max_long_edge` | `number` | Optional: length of the longer image edge in pixels. Default: 1024, maximum: 1568.

### Return value

Type | Description
---|---
`table` | A table of four image tables, in the order front, side, top, axo. Each image table has the keys of [`pyview.snapshot`](pyview.snapshot) and in addition:

Key | Type | Description
---|---|---
`name` | `string` | The view of the image: `"front"`, `"side"`, `"top"` or `"axo"`.

### Example:

```lua
for _, img in ipairs(pyview.snapshot_overview(512)) do
    pyui.alert(string.format("%s: %d x %d", img.name, img.width, img.height))
end
```

### Remarks:

- The function switches the active viewport to each of the four views in turn, zoomed to the visible parts. Afterwards the axo view remains active. Use [`pyview.get_view`](pyview.get_view) and [`pyview.set_view`](pyview.set_view) to restore the previous view.
- If a view cannot be rendered, the function raises a Lua error.

### Version Support:

Minimum PYTHA Version: **V27**

### See also:

[pyview](pyview), [pyview.snapshot](pyview.snapshot), [pyview.set_view](pyview.set_view)
