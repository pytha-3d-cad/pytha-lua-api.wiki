Lists all materials from a material file and returns them as material element handles.

Similar in spirit to [`pyux.list_files`](pyux.list_files), but for the materials contained inside a `.pymat` file.

```lua
pyux.list_materials(material_file_handle)
```

Parameter | Type | Description
---|---|---
`material_file_handle` | `directory_handle` | Handle to a material file (`.pymat`), for example returned by [`pyux.select_material`](pyux.select_material), [`pyux.select_file`](pyux.select_file) with type `"material"`, or [`pyux.get_library_handle_ex`](pyux.get_library_handle_ex) with type `"material"`

### Return value
Type | Description
---|---
`{material_handle_1, material_handle_2, ...}` | A Lua array containing element handles of all materials found in the material file

### Note:

The function loads the material file if necessary and returns only those materials whose stored material path matches the given material file.

### See also:

[pyux](pyux), [pytha.set_element_material](pytha.set_element_material), [pyux.select_material](pyux.select_material), [pyux.select_file](pyux.select_file), [pyux.get_library_handle_ex](pyux.get_library_handle_ex)
