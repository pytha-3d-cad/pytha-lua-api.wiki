Writes a string to a text file as it is.

```lua
pyio.write_text(file, text [, options])
```

Parameter | Type | Description
---|---|---
`file` | `path handle` | The file to write. The [path handle](pytha-Path-Handles) must grant write access.
`text` | `string` | The complete content of the file, as UTF-8.
`options` | `string` or `{...}` | Optional: the name of the encoding, or a table that may contain the following options:
`options.encoding` | `string` | Encoding of the output file: `"utf8"`, `"utf8-bom"`, `"utf16le"` or `"ascii"`. Default: `"utf8-bom"`
`options.newline` | `string` | The line break written for every line break in `text`: `"crlf"`, `"lf"` or `"cr"`. Default: `"crlf"`
`options.final_newline` | `boolean` | `true` ends the file with a line break. Default: `false`

### Return value
Type | Description
---|---
`boolean` | `true` on success, `false` if the file could not be written (see remarks)

### Example:

```lua
local text = "# Sample file\nHello World\n\nPi = 3.14\n"

local folder = pyui.select_folder("full")
if folder then
    pyio.write_text(folder:append_path("sample.txt"), text)
end
```

### Remarks:

The text is written unchanged; only its line breaks are replaced by the line break of the output format. In contrast to [pyio.write_lines](pyio.write_lines), no line break is appended at the end unless `final_newline` is set.

Characters the `"ascii"` encoding cannot represent are replaced.

`text` must be valid UTF-8 and must not contain a NUL character, otherwise a Lua error is raised. An unknown encoding or newline name raises a Lua error as well.

A writable [path handle](pytha-Path-Handles) can be obtained from [pyui.select_folder](pyui.select_folder) with `"full"` access. Passing a read-only handle raises an error. `false` is returned when the file cannot be opened or written.

Like the other `pyio.write_*` functions, writing to a file the plugin has chosen itself requires the parts list license. Without it the Lua error `No parts list license available` is raised; check beforehand with `pytha.check_license_parts_list()`.

### Version Support:

Minimum PYTHA Version: **V27**

### See also:

[pyio](pyio), [pyio.write_lines](pyio.write_lines), [pyio.parse_lines](pyio.parse_lines), [pyui.select_folder](pyui.select_folder)
