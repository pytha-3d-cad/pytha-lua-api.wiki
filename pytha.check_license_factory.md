Checks whether the Factory license is available.

```lua
pytha.check_license_factory()
```

### Return value
Type | Description
---|---
`boolean` | `true` if the Factory license is available, `false` otherwise

### Example:

```lua
if not pytha.check_license_factory() then
    pyui.alert("This plugin requires the Factory license.")
    return
end
```

### Remarks:

Use it to offer Factory related functionality of a plugin only where the license is present.

The function only queries the license. It never raises an error and can be called from every extension type.

### See also:

[pytha](pytha), [Workshop Functions](pytha-Workshop-Functions), [check_license_workshop](pytha.check_license_workshop), [check_license_nesting](pytha.check_license_nesting)
