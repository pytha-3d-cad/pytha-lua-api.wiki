Create an editable text box or edit control with [spin buttons](https://en.wikipedia.org/wiki/Spinner_(computing)). This text box type is preferentially used for the input of integers.

```lua
pyui.create_text_spin(dialog, col_spec [,text [,{bound_min, bound_max}]])
dialog:create_text_spin(col_spec [,text [,{bound_min, bound_max}]])
```
### Parameters

|| Type | Description |
|---|---|---|
`dialog` | `dialog_handle` | Dialog where the control is created
`col_spec` | `integer` or `{first, last}` | Index of the column or specification of the column-span, where the control is placed.
`text` | `string` | Optional: Initial text-content of the control
`bound_min` | `integer` | Optional: Lower limit of the spin button range
`bound_max` | `integer` | Optional: Upper limit of the spin button range
### Return value
Type | Description
---|---
`control_handle` | A handle to the newly created control

## Note

When the user changes the text in the control, the [on_change handler](pyui.set_on_change_handler) is called. 

`bound_min` and `bound_max` only limit the range of the spin buttons, but not any input in the text box.

## See also
[Control Gallery](pyui-control-gallery), [set_control_text](pyui.set_control_text), [set_on_change_handler](pyui.set_on_change_handler), [create_text_display](pyui.create_text_display), [create_label](pyui.create_label)