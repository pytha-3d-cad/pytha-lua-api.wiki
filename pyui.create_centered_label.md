Create a centered label or static text. For instructions how to use labels please refer to [create_label](pyui.create_label).

```lua
pyui.create_centered_label(dialog, col_spec [,text])
dialog:create_centered_label(col_spec, text)
```
### Parameters

|| Type | Description |
|---|---|---|
`dialog` | `dialog_handle` | Dialog where the control is created
`col_spec` | `integer` or `{first, last}` | Index of the column or specification of the column-span, where the control is placed.
`text` | `string` | Initial text-content of the control

### Return value
Type | Description
---|---
`control_handle` | A handle to the newly created control

## See also
[Control Gallery](pyui-control-gallery), [set_control_text](pyui.set_control_text), [create_label](pyui.create_label), [create_label_left](pyui.create_label_left), [create_label_top](pyui.create_label_top), [create_text_display](pyui.create_text_display)