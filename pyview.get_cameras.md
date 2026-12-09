Returns the handles of all cameras in the camera list.

```lua
pyview.get_cameras()
```

### Return value

Type | Description
---|---
`{element_handle, ...}` | A table of [element handles](pytha-Element-Handles) of type `"camera"`, in the order of the camera list. Empty if there are no cameras.

### Example:

```lua
for _, camera in ipairs(pyview.get_cameras()) do
    local v = pyview.get_view(camera)
    if v.name == "Entrance" then
        pyview.set_view(camera)
    end
end
```

### Version Support:

Minimum PYTHA Version: **V27**

### See also:

[pyview](pyview), [pyview.add_camera](pyview.add_camera), [pyview.get_view](pyview.get_view), [pyview.set_view](pyview.set_view), [element handles](pytha-Element-Handles)
