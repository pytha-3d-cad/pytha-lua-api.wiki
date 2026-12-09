Create a thumbnail preview: a framed area that displays the preview image of a material.

```lua
pyui.create_thumbnail_preview(dialog, col_spec [,text [, options]])
dialog:create_thumbnail_preview(col_spec [,text [, options]])
```

Parameter | Type | Description
---|---|---
`dialog` | `dialog_handle` | Dialog where the control is created
`col_spec` | `integer` or `{first, last}` | Index of the column or specification of the column-span, where the control is placed.
`text` | `string` | Not used. Pass `nil` if options follow.
`options` | `{...}` | Table of options

### Options

- `insert_after`: Optional `control_handle` of the same dialog. The new control is placed directly behind that control instead of at the end of the layout - see [Dialog Layout](pyui-Dialog-Layout).

### Return value
Type | Description
---|---
`control_handle` | A handle to the newly created control

### Remarks:

Assign the material to display with [set_control_element](pyui.set_control_element). Without an assigned material the preview stays empty.

Use [set_control_min_height](pyui.set_control_min_height) to give the preview more room.

### Example:

```lua
local preview = dialog:create_thumbnail_preview(2)
preview:set_control_min_height(60)

local material = pyux.select_material()
if material then
    preview:set_control_element(material)
end
```

### See also:
[Control Gallery](pyui-Control-Gallery), [set_control_element](pyui.set_control_element), [set_control_min_height](pyui.set_control_min_height), [create_image](pyui.create_image), [pyux.select_material](pyux.select_material)
