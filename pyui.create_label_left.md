Create a label or static text. For layout-purposes it is treated as belonging to the next control on its right hand side.

```lua
pyui.create_label_left(dialog, col_spec [,text])
dialog:create_label_left(col_spec, text)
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
[Control Gallery](pyui-control-gallery), [set_control_text](pyui.set_control_text), [create_label](pyui.create_label), [create_label_top](pyui.create_label_top), [create_centered_label](pyui.create_centered_label)