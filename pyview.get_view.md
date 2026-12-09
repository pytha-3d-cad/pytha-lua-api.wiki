Reads the view of the active viewport or the view stored in a camera of the camera list.

```lua
pyview.get_view([camera])
```

Parameter | Type | Description
---|---|---
`camera` | `element_handle` | Optional: an [element handle](pytha-Element-Handles) of type `"camera"`, e.g. from [`pyview.get_cameras`](pyview.get_cameras). Without it, the view of the active viewport is returned.

### Return value

Type | Description
---|---
`table` | A table describing the view, or `nil` if there is no view or the camera has been deleted. The keys depend on the view type:

Key | Type | Description
---|---|---
`view` | `string` | The view name: `"xy"`, `"xz"`, `"yz"`, `"-xy"`, `"-xz"`, `"-yz"`, `"axo"` or `"persp"`.
`view_min` | `{u,v}` | Plane views and axo view: lower left corner of the visible area, in the plane of the view.
`view_max` | `{u,v}` | Plane views and axo view: upper right corner of the visible area, in the plane of the view.
`center` | `{x,y,z}` | Axo view: the model point in the middle of the visible area. Perspective: the point the camera looks at.
`tilt` | `number` | Axo view: tilt angle in degrees.
`rotation` | `number` | Axo view: rotation angle in degrees.
`eyepoint` | `{x,y,z}` | Perspective: position of the camera.
`aperture` | `number` | Perspective: opening angle of the camera in degrees.
`aspect_ratio` | `number` | Perspective: ratio of width to height of the camera image.
`clip_near` | `number` | Perspective: distance of the near clipping plane.
`name` | `string` | Only with a camera handle: the name of the camera.

### Example:

```lua
local v = pyview.get_view()
if v and v.view == "persp" then
    pyui.alert(string.format("camera at %g, %g, %g", v.eyepoint[1], v.eyepoint[2], v.eyepoint[3]))
end

-- list the cameras with their view types
for _, camera in ipairs(pyview.get_cameras()) do
    local cv = pyview.get_view(camera)
    pyui.alert(cv.name .. ": " .. cv.view)
end
```

### Remarks:

- The returned table has the same keys as the parameter table of [`pyview.set_view`](pyview.set_view) and can be passed to it unchanged to restore the view. With a camera handle, the additional key `name` is ignored by `set_view`.
- A camera that holds several viewports returns the view of its active viewport.

### Version Support:

Minimum PYTHA Version: **V27**

### See also:

[pyview](pyview), [pyview.set_view](pyview.set_view), [pyview.get_cameras](pyview.get_cameras), [pyview.update_camera](pyview.update_camera), [element handles](pytha-Element-Handles)
