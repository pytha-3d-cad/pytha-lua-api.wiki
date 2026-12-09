Returns the path handle to a `.pyo` in the PYTHA library folder

```lua
pyux.get_library_handle(lib_type [,folder [,subfolder ...]]]) 
```

Parameter | Type | Description
---|---|---
`lib_type ` | `string` | `"library"` for the PYTHA library folder, `"plugin_library"` for the folder `library` inside the plugin folder. Any other value returns `nil`.
`folder` | `string` | Optional: Name of a folder in the PYTHA library.
`subfolder` | `string` | Optional: Name of a subfolder in `folder`

### Return value
Type | Description
---|---
`path_handle` | The first `.pyo` or `.pyox` file in the specified folder. `nil` if no `.pyo` or `.pyox` file is found at the given location.

The function will combine the installation path of the PYTHA library (e.g.`C:\Users\Public\PYTHA`) and the relative path given by `folder` and `subfolder` and subsequent levels to a full path (`C:\Users\Public\PYTHA\folder\subfolder`) and return the path handle to the first `.pyo` or `.pyox` file in this folder. 

### See also:

[pyux](pyux), [import_pyo](pytha.import_pyo), [select_pyo](pyux.select_pyo), [list_pyos](pyux.list_pyos)
