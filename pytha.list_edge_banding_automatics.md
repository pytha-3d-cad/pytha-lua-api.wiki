Returns the names of the edge banding automatics that are defined in PYTHA.

```lua
pytha.list_edge_banding_automatics()
```

### Return value
Type | Description
---|---
`{string, ...}` | A table containing the names of the edge banding automatics. The table is empty if no automatic is defined.

### Example:

```lua
local automatics = pytha.list_edge_banding_automatics()
for i, name in ipairs(automatics) do
    print(i, name)
end
```

### Remarks:

- The names are the ones shown in the `Workshop -> Edge banding -> Automatic` function of the PYTHA user interface. Pass one of them to [`apply_edge_banding_automatic`](pytha.apply_edge_banding_automatic).
- The function requires the **Edge banding** license, test for it with [`check_license_edge_banding`](pytha.check_license_edge_banding).

### Version Support:

Minimum PYTHA Version: **V27**

### See also:

[pytha](pytha), [Workshop Functions](pytha-Workshop-Functions), [apply_edge_banding_automatic](pytha.apply_edge_banding_automatic), [apply_edge_banding](pytha.apply_edge_banding), [check_license_edge_banding](pytha.check_license_edge_banding)
