Create a label or static text. Labels are most often used to label/describe another control. Sometimes, labels are used to display a value to the user (in this case, consider [`create_text_display`](pyui.create_text_display)). And sometimes, labels stand on their, e.g., for some instruction text (in this case, consider using [`create_standalone_label`](pyui.create_standalone_label) as this might result in different spacing).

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
- `insert_after`: Optional `control_handle` of the same dialog. The new control is placed directly behind that control instead of at the end of the layout - see [Dialog Layout](pyui-Dialog-Layout).

### Return value
Type | Description
---|---
`control_handle` | A handle to the newly created control

## See also
[Control Gallery](pyui-Control-Gallery), [set_control_text](pyui.set_control_text), [create_standalone_label](pyui.create_standalone_label), [create_text_display](pyui.create_text_display), [create_text_box](pyui.create_text_box)