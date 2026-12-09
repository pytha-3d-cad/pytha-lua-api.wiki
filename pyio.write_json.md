Writes a Lua data structure to a JSON file.

```lua
pyio.write_json(file, value [, options])
```

Parameter | Type | Description
---|---|---
`file` | `path handle` | The file to write. The [path handle](pytha-Path-Handles) must grant write access.
`value` | `table` | A Lua table that should be serialized to JSON
`options` | `string` or `{...}` | Optional: the name of the encoding, or a table that may contain the following options:
`options.encoding` | `string` | Encoding of the output file: `"utf8"` (default) or `"utf8-bom"`
`options.number_format` | `string` | Format of non-integer numbers: `"%.<n>f"` or `"%.<n>g"` with `n` from 0 to 17

### Return value
Type | Description
---|---
`boolean` | `true` on success, `false` if the file could not be written (see remarks)

### Example:

Writing the following Lua table

```lua
local data = {
  Type = "TEST",
  ["My Numbers"] = {1, 2, 3.5}
}

local folder = pyui.select_folder("full")
if folder then
    pyio.write_json(folder:append_path("sample.json"), data)
end
```

will create a JSON file with the following content:

```txt
{
  "Type": "TEST",
  "My Numbers": [1, 2, 3.5]
}
```

### Remarks:

Lua tables are automatically mapped to JSON structures.

If a table contains only consecutive integer keys starting at 1, it is written as a JSON array. Otherwise, it is written as a JSON object with string keys.

Lua values are converted as follows:

Lua Type | JSON equivalent
---|---
table (array-like) | JSON array `[...]`
table (key/value) | JSON object `{...}`
string | JSON string
number | JSON number
boolean | JSON `true` / `false`
nil | JSON `null`

Only string keys are written for JSON objects. Non-string keys are ignored.

Unsupported Lua types (e.g. functions, userdata) are written as `null`.

The output encoding is UTF-8, without a byte order mark unless `"utf8-bom"` is given.

Writing to a file the plugin has chosen itself requires the parts list license. Without it the Lua error `No parts list license available` is raised.

A writable [path handle](pytha-Path-Handles) can be obtained from [pyui.select_folder](pyui.select_folder) with `"full"` access. Passing a read-only handle raises an error. `false` is returned when the file cannot be opened or written.

### Version Support:

Minimum PYTHA Version: **V26**

### See also:

[pyio](pyio), [pyio.parse_json](pyio.parse_json), [pyui.select_folder](pyui.select_folder)
