Opens the file selector and returns a handle to a `.pyo` file.

```lua
pyux.select_pyo([old_file]) 
```

Parameter | Type | Description
---|---|---
`old_file` | `path_handle` | Optional: handle to a `.pyo` file

### Return value
Type | Description
---|---
`path_handle` | The new path handle. `nil` if selection was cancelled.

By passing `old_file` to the function, the file explorer will open the directory containing `old_file`.

### See also:

[pyux](pyux), [import_pyo](pytha.import_pyo), [list_pyos](pyux.list_pyos), [get_library_handle](pyux.get_library_handle)
