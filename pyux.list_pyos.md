Returns a list of handles to all `.pyo` and `.pyox` files in the given folder.

```lua
pyux.list_pyos([folder [,rebrowse]]) 
```

Parameter | Type | Description
---|---|---
`folder` | `path_handle` | Optional: handle to a directory or file
`rebrowse` | `boolean` | Optional: `true` opens the folder selection dialog, starting in `folder`
### Return value
Type | Description
---|---
`{path_handle, ...}` | Table containing path handles to all `.pyo` and `.pyox` files in the folder. `nil` if the selection was cancelled, or if neither `folder` nor `rebrowse` is given.

By passing `folder` to the function, the files of `folder` are listed. The folder selection dialog only opens if `rebrowse` is `true`.

### See also:

[pyux](pyux), [import_pyo](pytha.import_pyo), [select_pyo](pyux.select_pyo), [get_library_handle](pyux.get_library_handle)
