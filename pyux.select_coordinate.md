Pick a coordinate in the scene. 

```lua
pyux.select_coordinate([text [,options]]) 
```

Parameter | Type | Description
---|---|---
`text ` | `string` | Text that will be displayed in the input prompt during the selection
`options` | `{...}` | Optional: reserved for future use

### Return value
Type | Description
---|---
`{x,y,z}` | Coordinate of the picked point. `nil` if operation was cancelled.

## See also:

[pytha](pytha), [pyux](pyux), [pyux.clear_highlights](pyux.clear_highlights), [pyux.highlight_coordinate](pyux.highlight_coordinate), [pyux.select_part](pyux.select_part)

