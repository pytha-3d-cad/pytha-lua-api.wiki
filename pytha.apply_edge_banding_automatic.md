Applies an edge banding automatic to parts.

Similar to the `Workshop -> Edge banding -> Automatic` function in the PYTHA user interface, but without the dialog.

```lua
pytha.apply_edge_banding_automatic(element, automatic)
```

Parameter | Type | Description
---|---|---
`element` | `element_handle` or `{element_handle, ...}` | Element handle of a part or a group, or a table of such handles. For a group the automatic is applied to all parts of the group.
`automatic` | `string` | Name of the edge banding automatic, as returned by [`list_edge_banding_automatics`](pytha.list_edge_banding_automatics)

### Return value
None

### Example:

```lua
local parts = pyux.select_part(true, "Select the parts for the edge banding")
if parts then
    local automatics = pytha.list_edge_banding_automatics()
    if #automatics > 0 then
        pytha.apply_edge_banding_automatic(parts, automatics[1])
    end
end
```

### Remarks:

- The edges and the edge banding materials are determined by the rules of the automatic. To assign edge banding to single edges, use [`apply_edge_banding`](pytha.apply_edge_banding).
- If no automatic with the given name exists, nothing is changed and no error is raised.
- The function requires the **Edge banding** license, test for it with [`check_license_edge_banding`](pytha.check_license_edge_banding).

### Version Support:

Minimum PYTHA Version: **V27**

### See also:

[pytha](pytha), [Workshop Functions](pytha-Workshop-Functions), [list_edge_banding_automatics](pytha.list_edge_banding_automatics), [apply_edge_banding](pytha.apply_edge_banding), [remove_edge_banding](pytha.remove_edge_banding), [check_license_edge_banding](pytha.check_license_edge_banding)
