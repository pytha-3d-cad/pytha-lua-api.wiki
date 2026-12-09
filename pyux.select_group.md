Allows the user to select one or multiple groups in the scene.

```lua
pyux.select_group(allow_multi_selection [,text])
```

Parameter | Type | Description
---|---|---
`allow_multi_selection` | `boolean` | `false`: a single group can be selected. `true`: multiple groups can be selected
`text` | `string` | Text that will be displayed in the input prompt during the selection of a single group

### Return value
Type | Description
---|---
`{element_handle, ...}` | A table containing the element handles of the selected groups
`nil` | If operation was cancelled

The function will open the group selection menu in the vertical menu. The script execution will be suspended until the user finished the selection.

### Example:

```lua
local groups = pyux.select_group(false, pyloc "Select the cabinet")
if groups then
    local members = pytha.get_group_members(groups[1])
    pyui.alert(#members .. " members")
end
```

### See also:

[pytha](pytha), [pyux](pyux), [pyux.select_part](pyux.select_part), [Groups](pytha-Groups), [pyux.highlight_element](pyux.highlight_element), [pyux.clear_highlights](pyux.clear_highlights)
