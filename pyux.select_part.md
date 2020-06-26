Allows the user to select one or multiple parts in the scene. 

```lua
pyux.select_part(allow_multi_selection [,options]) 
```

Parameter | Type | Description
---|---|---
`allow_multi_selection` | `boolean` | `False`: a single part can be selected. `True`: multiple parts can be selected
`options` | `{...}` | Optional: reserved for future use

### Return value
Type | Description
---|---
`{element_handle, ...}` | A table containing the element handles of the selected parts 
`nil` | If operation was cancelled

The function will open the part selection menu in the vertical menu. The script execution will be suspended until the user finished the selection.


## See also:

[pytha](pytha), [pyux](pyux), [pyux.highlight_element](pyux.highlight_element), [pyux.clear_highlights](pyux.clear_highlights), [select_coordinate](pyux.select_coordinate)
