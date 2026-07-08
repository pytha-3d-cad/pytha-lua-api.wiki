Create a multi-line editable text box. Use this instead of [`create_text_box`](pyui.create_text_box) when the user should enter or edit text that spans several lines.

```lua
pyui.create_text_area(dialog, col_spec [,text])
dialog:create_text_area(col_spec [,text])
```
### Parameters

|| Type | Description |
|---|---|---|
`dialog` | `dialog_handle` | Dialog where the control is created
`col_spec` | `integer` or `{first, last}` | Index of the column or specification of the column-span, where the control is placed.
`text` | `string` | Optional: Initial text-content of the control

### Return value
Type | Description
---|---
`control_handle` | A handle to the newly created control

## Note

When the user changes the text in the control, the [on_change handler](pyui.set_on_change_handler) is called.

## See also
[Control Gallery](pyui-control-gallery), [set_control_text](pyui.set_control_text), [set_on_change_handler](pyui.set_on_change_handler), [create_text_box](pyui.create_text_box), [create_text_display_area](pyui.create_text_display_area)
