Adds a new camera to the camera list. The camera stores the current view or a view described by parameters.

```lua
pyview.add_camera(name, [options])
```

Parameter | Type | Description
---|---|---
`name` | `string` | The name of the camera.
`options` | `{...}` | Optional: a table of view parameters with the same keys as in [`pyview.set_view`](pyview.set_view). Every key the table does not mention keeps its current value, except the visible area: without `view_min` and `view_max` the view is zoomed to the visible parts. Without `options`, the current view is stored.

### Return value

Type | Description
---|---
`element_handle` | An [element handle](pytha-Element-Handles) of type `"camera"`.

### Example:

```lua
-- store the current view
local current = pyview.add_camera("Current")

-- store a perspective without changing the display
local entrance = pyview.add_camera("Entrance", {view = "persp",
                                                eyepoint = {-3000, -4000, 1700},
                                                center = {1000, 500, 800}})

-- switch to it later
pyview.set_view(entrance)
```

### Remarks:

- Adding a camera does not change the current display.
- Without `options`, the camera stores the complete current display state, including a layout with several viewports. With `options`, it stores a single view.
- Without `options` and without a current view, the function raises a Lua error.

### Version Support:

Minimum PYTHA Version: **V27**

### See also:

[pyview](pyview), [pyview.update_camera](pyview.update_camera), [pyview.delete_camera](pyview.delete_camera), [pyview.get_cameras](pyview.get_cameras), [pyview.set_view](pyview.set_view), [element handles](pytha-Element-Handles)
