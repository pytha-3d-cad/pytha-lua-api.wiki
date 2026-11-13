Create a button that the user can press. If you want to create an Ok or Cancel button, see [create_ok_button](pyui.create_ok_button) or [create_cancel_button](pyui.create_cancel_button) instead.

```lua
pyui.create_button(dialog, col_spec [,text [, options]])
dialog:create_button(col_spec, text [, options])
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

## Note

When the user pushes the button, the [on_click handler](pyui.set_on_click_handler) is called.

Starting with V27 the button can display an icon next to its text, see [set_control_icon](pyui.set_control_icon).

## See also
[Control Gallery](pyui-Control-Gallery), [set_control_text](pyui.set_control_text), [set_control_icon](pyui.set_control_icon), [set_on_click_handler](pyui.set_on_click_handler), [create_ok_button](pyui.create_ok_button), [create_cancel_button](pyui.create_cancel_button)