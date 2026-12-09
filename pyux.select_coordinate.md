Pick a coordinate in the scene. 

```lua
pyux.select_coordinate([points_only [,text [,options]]]) 
```

Parameter | Type | Description
---|---|---
`points_only` | `boolean` | `true`: function only returns when an object point was picked. `false`: any coordinate can be picked (default)
`text` | `string` | Text that will be displayed in the input prompt during the selection
`options` | `{...}` | Optional: reserved for future use

### Return value
Type | Description
---|---
`{x,y,z}` | Coordinate of the picked point. `nil` if operation was cancelled.

### See also:

[pytha](pytha), [pyux](pyux), [pyux.clear_highlights](pyux.clear_highlights), [pyux.highlight_coordinate](pyux.highlight_coordinate), [pyux.select_part](pyux.select_part)

