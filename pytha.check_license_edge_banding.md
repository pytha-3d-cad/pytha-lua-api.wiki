Checks whether the edge banding license is available.

```lua
pytha.check_license_edge_banding()
```

### Return value
Type | Description
---|---
`boolean` | `true` if the edge banding license is available, `false` otherwise

### Example:

```lua
if not pytha.check_license_edge_banding() then
    pyui.alert("This plugin requires the edge banding license.")
    return
end
```

### Remarks:

The edge banding functions such as [`pytha.apply_edge_banding`](pytha.apply_edge_banding) raise a Lua error without this license. Check beforehand to give the user a clear message or to offer a reduced range of functions.

The function only queries the license. It never raises an error and can be called from every extension type.

### See also:

[pytha](pytha), [Workshop Functions](pytha-Workshop-Functions), [apply_edge_banding](pytha.apply_edge_banding), [check_license_workshop](pytha.check_license_workshop)
