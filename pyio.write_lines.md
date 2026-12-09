Writes a table of strings to a text file, one entry per line.

```lua
pyio.write_lines(file, lines [, options])
```

Parameter | Type | Description
---|---|---
`file` | `path handle` | The file to write. The [path handle](pytha-Path-Handles) must grant write access.
`lines` | `{ (string)* }` | A table of strings, each entry represents one line
`options` | `string` or `{...}` | Optional: the name of the encoding, or a table that may contain the following options:
`options.encoding` | `string` | Encoding of the output file: `"utf8"`, `"utf8-bom"`, `"utf16le"` or `"ascii"`. Default: `"utf8-bom"`
`options.newline` | `string` | Line break of the output file: `"crlf"`, `"lf"` or `"cr"`. Default: `"crlf"`
`options.final_newline` | `boolean` | `false` omits the line break after the last line. Default: `true`

### Return value
Type | Description
---|---
`boolean` | `true` on success, `false` if the file could not be written (see remarks)

### Example:

Writing the following Lua table

```lua
local lines = {
    "# Sample file",
    "Hello World",
    "",
    "Pi = 3.14"
}

local folder = pyui.select_folder("full")
if folder then
    pyio.write_lines(folder:append_path("sample.txt"), lines)
end
```

will create a text file with the following content:

```txt
# Sample file
Hello World

Pi = 3.14
```

### Remarks:

Each entry in the table is written as a separate line in the file. A newline is automatically appended after every line.

If a table entry is `nil` or cannot be converted to a string, it is treated as an empty line.

Supported encodings are UTF-8 (with or without BOM), UTF-16 (little endian) and ASCII. If no encoding is specified, UTF-8 with BOM is used.

Unless `newline` is given, Windows-style line endings (`CR+LF`) are written.

Writing to a file the plugin has chosen itself requires the parts list license. Without it the Lua error `No parts list license available` is raised.

A writable [path handle](pytha-Path-Handles) can be obtained from [pyui.select_folder](pyui.select_folder) with `"full"` access. Passing a read-only handle raises an error. `false` is returned when the file cannot be opened or written.

### Version Support:

Minimum PYTHA Version: **V26**

### See also:

[pyio](pyio), [pyio.parse_lines](pyio.parse_lines), [pyui.select_folder](pyui.select_folder)
