Create a drop-down list for the user to select a linetype. This list cannot be modified.
 
```lua
pyui.create_linetype_list(dialog, col_spec [,text [, options]])
dialog:create_linetype_list(col_spec [,text [, options]])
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

## Events

When the user changes the selected linetype in the drop-list, the [on_change handler](pyui.set_on_change_handler) is called `on_change_handler(text, new_index)` with one string argument of the selected linetype and one integer argument for the index of the newly selected linetype.

### See also:
[Control Gallery](pyui-Control-Gallery), [insert_control_item](pyui.insert_control_item), [set_control_selection](pyui.set_control_selection), [reset_content](pyui.reset_content), [set_on_change_handler](pyui.set_on_change_handler), [create_drop_list](pyui.create_drop_list), [create_combo_box](pyui.create_combo_box), [create_pen_list](pyui.create_pen_list), [create_layer_list](pyui.create_layer_list)