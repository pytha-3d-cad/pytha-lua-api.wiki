Parses a string containing one or multiple numeric values to numbers. 

```lua
pyui.parse_number(string)
```
### Parameters

|| Type | Description |
|---|---|---|
`string` | `string` | String to be parsed

### Return value
Type | Description
---|---
`number1 [,number2, ...]` | The parsed numbers

## Note

Multiple numbers that are separated by commata will result in multiple return values. 

To parse length values the use of [pyui.parse_length](pyui.parse_length) is preferred.


## See also
[pyui](pyui), [format_number](pyui.format_number), [parse_length](pyui.parse_length)