Create a check box for the user to select an option (yes or no). Use the [`set_control_checked`](pyui.set_control_checked) function to initialize the control state.
 
```lua
pyui.create_check_box(dialog, col_spec [,text [, options]])
dialog:create_check_box(col_spec, text [, options])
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

When the user changes the state of the check box (e.g. by clicking on it), the [on_click handler](pyui.set_on_click_handler) is called `on_click_handler(new_state)` with one boolean parameter `new_state` for the new state of the checkbox.

## See also
[Control Gallery](pyui-Control-Gallery), [set_control_text](pyui.set_control_text), [set_control_checked](pyui.set_control_checked), [set_on_click_handler](pyui.set_on_click_handler), [create_radio_button](pyui.create_radio_button)