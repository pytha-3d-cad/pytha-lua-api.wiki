Create an editable text box or edit control with [spin buttons](https://en.wikipedia.org/wiki/Spinner_(computing)). This text box type is preferentially used for the input of integers.

```lua
pyui.create_text_spin(dialog, col_spec [,text [, options]])
dialog:create_text_spin(col_spec [,text [, options]])
```
### Parameters

|| Type | Description |
|---|---|---|
`dialog` | `dialog_handle` | Dialog where the control is created
`col_spec` | `integer` or `{first, last}` | Index of the column or specification of the column-span, where the control is placed.
`text` | `string` | Optional: Initial text-content of the control
`options` | `{...}` | Table of options

### Options

- `insert_after`: Optional `control_handle` of the same dialog. The new control is placed directly behind that control instead of at the end of the layout - see [Dialog Layout](pyui-Dialog-Layout).

### Return value
Type | Description
---|---
`control_handle` | A handle to the newly created control

## Note

When the user changes the text in the control, the [on_change handler](pyui.set_on_change_handler) is called. 

By default the range of the spin button is set from 1 to 100. To change this range use [set_control_range](pyui.set_control_range).

## See also
[Control Gallery](pyui-Control-Gallery), [set_control_text](pyui.set_control_text), [set_control_range](pyui.set_control_range), [set_on_change_handler](pyui.set_on_change_handler), [create_text_display](pyui.create_text_display), [create_label](pyui.create_label)