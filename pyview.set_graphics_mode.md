Switches display options of the graphics, such as solid display, edges, shadows or transparency.

```lua
pyview.set_graphics_mode(options)
```

Parameter | Type | Description
---|---|---
`options` | `{...}` | A table of display options. Every key the table does not mention keeps its current value.
`options.solid` | `boolean` | Solid display of the parts.
`options.shaded` | `boolean` | Shaded display.
`options.edges` | `boolean` | Display of the edges.
`options.hidden_edges` | `boolean` | Display of hidden edges.
`options.shadows` | `boolean` | Shadows on the ground plane.
`options.material` | `boolean` | Display of the materials.
`options.transparency` | `boolean` | Transparent display.
`options.xray` | `boolean` | X-ray display.
`options.antialiasing` | `boolean` | Antialiasing.
`options.raster` | `boolean` | Display of the grid.
`options.axes` | `boolean` | Display of the coordinate axes.

### Return value

None

### Example:

```lua
-- solid with materials and shadows, without the grid
pyview.set_graphics_mode({solid = true, material = true, shadows = true, raster = false})
```

### Version Support:

Minimum PYTHA Version: **V27**

### See also:

[pyview](pyview), [pyview.snapshot](pyview.snapshot)
