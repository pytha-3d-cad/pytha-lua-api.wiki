Switches the active viewport to a view. The view is given by its name, by a camera of the camera list, or by a table of view parameters.

```lua
pyview.set_view(view)
```

Parameter | Type | Description
---|---|---
`view` | `string`, `element_handle` or `{...}` | A view name, a [camera handle](pyview#cameras) or a table of view parameters as described below.

**View name**: one of the names listed in [Views](pyview#views), e.g. `"xy"`, `"front"`, `"axo"` or `"persp"`. The view is zoomed to the visible parts.

**Camera handle**: an [element handle](pytha-Element-Handles) of type `"camera"`, e.g. from [`pyview.get_cameras`](pyview.get_cameras). The stored camera is applied.

**Table of view parameters**: Every key the table does not mention keeps its current value, except the visible area: without `view_min` and `view_max` the view is zoomed to the visible parts.

Key | Type | Description
---|---|---
`view` | `string` | The view name. Default: the type of the current view.
`view_min` | `{u,v}` | Lower left corner of the visible area, in the plane of the view. Only for plane views and the axo view, and only together with `view_max`.
`view_max` | `{u,v}` | Upper right corner of the visible area, in the plane of the view.
`tilt` | `number` | Axo view: tilt angle in degrees.
`rotation` | `number` | Axo view: rotation angle in degrees.
`center` | `{x,y,z}` | Axo view: the model point shown in the middle of the visible area (only together with `view_min` and `view_max`). Perspective: the point the camera looks at.
`eyepoint` | `{x,y,z}` | Perspective: position of the camera.
`aperture` | `number` | Perspective: opening angle of the camera in degrees.
`aspect_ratio` | `number` | Perspective: ratio of width to height of the camera image.
`clip_near` | `number` | Perspective: distance of the near clipping plane.

### Return value

None

### Example:

```lua
-- standard front view, zoomed to the visible parts
pyview.set_view("front")

-- top view showing the area from (0, 0) to (2000, 1000)
pyview.set_view({view = "xy", view_min = {0, 0}, view_max = {2000, 1000}})

-- axo view with own angles, 3000 wide around a point
pyview.set_view({view = "axo", tilt = 30, rotation = 45,
                 center = {1000, 500, 400}, view_min = {-1500, -1000}, view_max = {1500, 1000}})

-- perspective from a given position
pyview.set_view({view = "persp", eyepoint = {-3000, -4000, 1700}, center = {1000, 500, 800}})

-- restore a view read earlier
local saved = pyview.get_view()
pyview.set_view("top")
pyview.set_view(saved)
```

### Remarks:

- `set_view` replaces the view the user is currently working in. An unexpected change of the scene view can be confusing for the user, so use it with care and only where the plugin's purpose clearly calls for it. To keep the user's view, store it with [`pyview.get_view`](pyview.get_view) beforehand and restore it afterwards.
- A table without `view_min` and `view_max` zooms the view to the visible parts, like a view name does.
- For the axo view, `view_min` and `view_max` only define the size of the visible area. Its position is given by `center`; without `center` the area is placed around the middle of the visible parts.
- In the perspective, every camera parameter that is not given keeps its current value.
- The table returned by [`pyview.get_view`](pyview.get_view) can be passed to `set_view` unchanged to restore a view.
- An unknown view name raises a Lua error.

### Version Support:

Minimum PYTHA Version: **V27**

### See also:

[pyview](pyview), [pyview.get_view](pyview.get_view), [pyview.add_camera](pyview.add_camera), [pyview.get_cameras](pyview.get_cameras), [element handles](pytha-Element-Handles)
