Changes the view or the name of a camera in the camera list.

```lua
pyview.update_camera(camera, changes)
```

Parameter | Type | Description
---|---|---
`camera` | `element_handle` | An [element handle](pytha-Element-Handles) of type `"camera"`.
`changes` | `{...}` | The fields to change. Every field the table does not mention keeps its value stored in the camera.
`changes.name` | `string` | The new name of the camera.
`changes.*` | | The view parameters, with the same keys as in [`pyview.set_view`](pyview.set_view).

### Return value

None

### Example:

```lua
local camera = pyview.add_camera("Detail", {view = "xy", view_min = {0, 0}, view_max = {1000, 600}})

-- rename only
pyview.update_camera(camera, {name = "Detail A"})

-- move the visible area
pyview.update_camera(camera, {view_min = {500, 0}, view_max = {1500, 600}})
```

### Remarks:

- Updating a camera does not change the current display, even if the camera is the one currently shown.
- If `changes` contains only `name`, the stored view stays as it is. As soon as one view parameter is given, the camera stores a single view.
- If the view type stays the same and neither `view_min` nor `view_max` is given, the visible area stored in the camera is kept. For the axo view this only applies if `tilt` and `rotation` are unchanged.
- An empty `name` is ignored.

### Version Support:

Minimum PYTHA Version: **V27**

### See also:

[pyview](pyview), [pyview.add_camera](pyview.add_camera), [pyview.get_view](pyview.get_view), [pyview.delete_camera](pyview.delete_camera), [element handles](pytha-Element-Handles)
