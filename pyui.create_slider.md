Create a slider for the user to select an integer value within a range by dragging a handle.

```lua
pyui.create_slider(dialog, col_spec [,text [, options]])
dialog:create_slider(col_spec [,text [, options]])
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

Use [`set_control_range`](pyui.set_control_range) to define the value range of the slider. When the user moves the slider, the [on_change handler](pyui.set_on_change_handler) is called.

### See also:
[Control Gallery](pyui-Control-Gallery), [set_control_range](pyui.set_control_range), [set_on_change_handler](pyui.set_on_change_handler), [create_text_spin](pyui.create_text_spin)
