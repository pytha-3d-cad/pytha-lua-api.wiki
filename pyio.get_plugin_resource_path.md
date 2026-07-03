Returns a [path handle](pytha-Path-Handles) to the plugin's own resource directory.

A plugin may ship read-only resource files in a `resource` sub-folder of its installation folder. This function exposes that folder to the plugin.

```lua
pyio.get_plugin_resource_path()
pyio.get_plugin_resource_path(rel_path)
```

Parameter | Type | Description
---|---|---
`rel_path` | `string` | (Optional) A relative path below the resource directory. Both `\` and `/` are accepted as separators. `..` components, invalid characters, and a leading separator are rejected.

### Return value

Type | Description
---|---
`path handle` | A recursive, read-only handle. Without `rel_path` it refers to the resource directory itself; with `rel_path` it refers to the addressed resource below it.

### Example:

```lua
local resources = pyio.get_plugin_resource_path()
local door = pyio.get_plugin_resource_path("models/door.pyo")
pytha.import_pyo(door)
```

### Remarks:

Unlike the other path APIs, the validity of the addressed path is checked immediately, so a missing resource is reported when the handle is requested rather than on first access.

The function will raise an error if
- the `resource` directory is missing
- `rel_path` is given but no file system object exists at the resulting path
- `rel_path` uses a leading separator, a `..` component, or an invalid character

### Version Support:

Minimum PYTHA Version: **V26**

## See also:

[pyio](pyio), [Path Handles](pytha-Path-Handles), [pyio.append_path](pyio.append_path), [pyio.list_directory](pyio.list_directory), [import_pyo](pytha.import_pyo)
