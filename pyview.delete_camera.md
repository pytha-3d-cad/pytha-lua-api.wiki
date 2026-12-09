Deletes a camera from the camera list.

```lua
pyview.delete_camera(camera)
```

Parameter | Type | Description
---|---|---
`camera` | `element_handle` | An [element handle](pytha-Element-Handles) of type `"camera"`.

### Return value

None

### Example:

```lua
for _, camera in ipairs(pyview.get_cameras()) do
    if pyview.get_view(camera).name == "Temp" then
        pyview.delete_camera(camera)
    end
end
```

### Remarks:

- The current display is not changed.
- After deletion, [`pyview.get_view`](pyview.get_view) returns `nil` for the handle.

### Version Support:

Minimum PYTHA Version: **V27**

### See also:

[pyview](pyview), [pyview.add_camera](pyview.add_camera), [pyview.get_cameras](pyview.get_cameras), [element handles](pytha-Element-Handles)
