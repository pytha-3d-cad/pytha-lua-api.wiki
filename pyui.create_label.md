Create a label or static text. Labels are most often used to label/describe another control (in this case, consider [`pyui.create_label_left()`](pyui.create_label_left) or [`pyui.create_label_top()`](pyui.create_label_top) which may result in a tighter layout). Sometimes, labels are used to display a value to the user (in this case, consider [`pyui.create_text_display()`](pyui.create_text_display)). And sometimes, labels stand on their, e.g., for some instruction text (in this case, `pyui.create_label()` is the right function).

```lua
pyui.create_label(dialog, col_spec [,text [, options]])
dialog:create_label(col_spec [,text [, options]])
```
### Parameters

|| Type | Description |
|---|---|---|
`dialog` | `dialog_handle` | Dialog where the control is created
`col_spec` | `integer` or `{first, last}` | Index of the column or specification of the column-span, where the control is placed.
`text` | `string` | Initial text-content of the control
`options` | `{...}` | Table of options

### Options

- `align`: Optional alignment of the text `"left"`, `"center"` or `"right"` 

### Return value
Type | Description
---|---
`control_handle` | A handle to the newly created control

## See also
[Control Gallery](pyui-control-gallery), [set_control_text](pyui.set_control_text), [create_centered_label](pyui.create_centered_label), [create_label_left](pyui.create_label_left), [create_label_top](pyui.create_label_top), [create_text_display](pyui.create_text_display)