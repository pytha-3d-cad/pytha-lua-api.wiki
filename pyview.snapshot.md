Renders a viewport to a PNG image in memory.

```lua
pyview.snapshot([viewport], [max_long_edge])
```

Parameter | Type | Description
---|---|---
`viewport` | `number` | Optional: index of the viewport. Default: the active viewport.
`max_long_edge` | `number` | Optional: length of the longer image edge in pixels. Default: 1024, maximum: 1568.

### Return value

Type | Description
---|---
`table` | A table describing the image:

Key | Type | Description
---|---|---
`data` | `string` | The PNG image, base64-encoded.
`mime_type` | `string` | Always `"image/png"`.
`width` | `number` | Width of the image in pixels.
`height` | `number` | Height of the image in pixels.

### Example:

```lua
local img = pyview.snapshot(nil, 800)
pyui.alert(string.format("%d x %d pixels, %d bytes base64", img.width, img.height, #img.data))
```

### Remarks:

- The aspect ratio of the image is that of the viewport.
- The image is rendered directly at the requested size; no file is written.
- The image shows the complete viewport, i.e. the area the relative viewport coordinates of the picking functions such as [`pyux.identify_part`](pyux.identify_part) refer to.
- If the view cannot be rendered, the function raises a Lua error.

### Version Support:

Minimum PYTHA Version: **V27**

### See also:

[pyview](pyview), [pyview.snapshot_overview](pyview.snapshot_overview), [pyview.set_view](pyview.set_view), [pyview.set_graphics_mode](pyview.set_graphics_mode)
