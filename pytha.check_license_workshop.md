Checks whether the Workshop license is available.

```lua
pytha.check_license_workshop()
```

### Return value
Type | Description
---|---
`boolean` | `true` if the Workshop license is available, `false` otherwise

### Example:

```lua
if not pytha.check_license_workshop() then
    pyui.alert("This plugin requires the Workshop license.")
    return
end
```

### Remarks:

The [Workshop functions](pytha-Workshop-Functions) raise a Lua error without this license. Check beforehand to give the user a clear message or to offer a reduced range of functions.

The function only queries the license. It never raises an error and can be called from every extension type.

### See also:

[pytha](pytha), [Workshop Functions](pytha-Workshop-Functions), [check_license_edge_banding](pytha.check_license_edge_banding), [check_license_nesting](pytha.check_license_nesting), [check_license_factory](pytha.check_license_factory)
