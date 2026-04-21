Returns a material element handle for a material with the given name from a material file.

```lua
pyux.get_material(material_file_handle, material_name)
```

Parameter | Type | Description
---|---|---
`material_file_handle` | `directory_handle` | Handle to a material file (`.pymat`)
`material_name` | `string` | Name of the material inside the material file

### Return value
Type | Description
---|---
`material_handle` | Element handle of the material with the given name
`nil` | Returned if no material with that name was found in the given material file

### Note:

If multiple loaded materials share the same name, only a material whose stored material path matches the given material file is returned.

### See also:

[pyux](pyux), [pyux.list_materials](pyux.list_materials), [pyux.select_material](pyux.select_material), [pytha.set_element_material](pytha.set_element_material)
