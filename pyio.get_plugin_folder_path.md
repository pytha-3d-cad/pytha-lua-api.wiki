Returns a [path handle](pytha-Path-Handles) to the plugin's own installation folder.

A plugin may ship read-only files (e.g. in a `resource` sub-folder) alongside its code. This function exposes the plugin folder so those files can be reached.

```lua
pyio.get_plugin_folder_path()
pyio.get_plugin_folder_path(rel_path)
```

Parameter | Type | Description
---|---|---
`rel_path` | `string` | (Optional) A relative path below the plugin folder. Both `\` and `/` are accepted as separators. `..` components, invalid characters, and a leading separator are rejected.

### Return value

Type | Description
---|---
`path handle` | A path handle to the destination file or folder. The path handle is read-only, but recursively listable. Without `rel_path` it refers to the plugin folder itself; with `rel_path` it refers to the addressed resource below it.

### Example:

```lua
local plugin_folder = pyio.get_plugin_folder_path()
local door = pyio.get_plugin_folder_path("resource/models/door.pyo")
pytha.import_pyo(door)
```

### Remarks:

When `rel_path` is given, the existence of the addressed file system object is checked immediately, so a missing resource is reported when the handle is requested rather than on first access.

The function will raise an error if
- `rel_path` is given but no file system object exists at the resulting path
- `rel_path` uses a leading separator, a `..` component, or an invalid character

### Version Support:

Minimum PYTHA Version: **V26**

### See also:

[pyio](pyio), [Path Handles](pytha-Path-Handles), [pyio.append_path](pyio.append_path), [pyio.list_folder](pyio.list_folder), [import_pyo](pytha.import_pyo)
