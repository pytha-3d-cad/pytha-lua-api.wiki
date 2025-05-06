Parses the lines of a text-file to a table of strings. 

```lua
pyio.parse_lines(file) 
```

Parameter | Type | Description
---|---|---
`file` | `file handle` | The file that should be read


### Return value
Type | Description
---|---
`{ (string)* }` | A table of strings

### Example:

For example, a text file with the following content

```txt
# Sample file
Hello World

Pi = 3.14
```

would result in the following lua table

```lua 
{ "# Sample file", "Hello World", "", "Pi = 3.14" }
```

### Remarks:

The encoding of the text-file is automatically detected. UTF8, UTF8 with BOM, UTF16LE with BOM and ASCII are supported. If the encoding can be chosen freely, the either UTF8 with BOM or UTF16 with BOM are recommended. For UTF8 without BOM / ASCII, there's a small risk that the encoding might not be detected correctly.

For line endings, Windows and Unix line endings (CR+LF and LF) are equally supported.




## See also:

[pyio](pyio), [pyio.parse_csv](pyio.parse_csv)
