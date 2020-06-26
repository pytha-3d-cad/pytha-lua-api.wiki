Parses a string containing one or multiple length values to numbers. 

```lua
pyui.parse_length(string)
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
`pyui.parse_length` will parse length units and convert them into the working unit properly (e.g. `1m` will be converted to `1000` when working in `mm`). 

Multiple numbers that are separated by commata will result in multiple return values. 


## See also
[pyui](pyui), [parse_length](pyui.parse_length), [format_number](pyui.format_number)