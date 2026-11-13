Create a radio button for the user to select one of multiple options. After creating the radio button for the first option with this function, use [`create_linked_radio_button`](pyui.create_linked_radio_button) for the subsequent options. Use the [`set_control_checked`](pyui.set_control_checked) function to initialize the radio button state.

Note that the [drop list](pyui.create_drop_list) is another way to let the user select one of multiple options. The drop list is more compact but also more cumbersome to use.
 
```lua
pyui.create_radio_button(dialog, col_spec [,text [, options]])
dialog:create_radio_button(col_spec, text [, options])
```
### Parameters

|| Type | Description |
|---|---|---|
`dialog` | `dialog_handle` | Dialog where the control is created
`col_spec` | `integer` or `{first, last}` | Index of the column or specification of the column-span, where the control is placed.
`text` | `string` | Initial text-content of the control
`options` | `{...}` | Table of options

### Options

- `insert_after`: Optional `control_handle` of the same dialog. The new control is placed directly behind that control instead of at the end of the layout - see [Dialog Layout](pyui-Dialog-Layout).

### Return value
Type | Description
---|---
`control_handle` | A handle to the newly created control

## Events

When the user changes the selected option of a radio button group, (e.g. by clicking on one button), the [on_click handler](pyui.set_on_click_handler) for the newly selected option is called.

## See also
[Control Gallery](pyui-Control-Gallery), [set_control_text](pyui.set_control_text), [set_control_checked](pyui.set_control_checked), [set_on_click_handler](pyui.set_on_click_handler), [create_linked_radio_button](pyui.create_linked_radio_button), [create_check_box](pyui.create_check_box), [create_drop_list](pyui.create_drop_list)