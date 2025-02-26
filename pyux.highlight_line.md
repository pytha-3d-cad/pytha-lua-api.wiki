Highlights a line given by two 3D coordinates in the scene. 

```lua
pyux.highlight_line(coordinate1, coordinate2 [,options]) 
```

Parameter | Type | Description
---|---|---
`coordinate1` | `{x,y,z}` | 3D start coordinate of the line
`coordinate2 ` | `{x,y,z}` | 3D end coordinate of the line
`options` | `{...}` | Optional: a table that may contain the following options:
`options.pen` | `integer` | The index of the giving the orientation of the pivot point. The values can be `"mid"` (default), `"low"` or `"high"`. 
`options.arrow` | `boolean` | A boolean that specifies whether the line is drawn with an arrow at its end coordinate: `false` (default) or `true`. `options.text` | `string` | A string to be displayed above the line, intended to indicate the distance between two points. May be 'nil'.


To remove the highlight line use [pyux.clear_highlights](pyux.clear_highlights)

## See also:

[pytha](pytha), [pyux](pyux), [pyux.clear_highlights](pyux.clear_highlights), [pyux.highlight_coordinate](pyux.highlight_coordinate), [pyux.highlight_element](pyux.highlight_element), [pyux.select_coordinate](pyux.select_coordinate)

