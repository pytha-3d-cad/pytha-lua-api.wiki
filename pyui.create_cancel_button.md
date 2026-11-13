Create the Cancel button. When the user presses the Cancel button, the plugin is terminated and control returns to PYTHA.

```lua
pyui.create_cancel_button(dialog, col_spec [,text [, options]])
dialog:create_cancel_button(col_spec, text [, options])
```
### Parameters

|| Type | Description |
|---|---|---|
`dialog` | `dialog_handle` | Dialog where the control is created
`col_spec` | `integer` or `{first, last}` | Index of the column or specification of the column-span, where the control is placed.
`text` | `string` | Optional: Should be left out to get a consistent translation of "Cancel"
`options` | `{...}` | Table of options

### Options

- `insert_after`: Optional `control_handle` of the same dialog. The new control is placed directly behind that control instead of at the end of the layout - see [Dialog Layout](pyui-Dialog-Layout).

### Return value
Type | Description
---|---
`control_handle` | A handle to the newly created control

### Remarks:

There is no on_click handler for the Cancel-button!

## See also
[Control Gallery](pyui-Control-Gallery), [set_control_text](pyui.set_control_text), [create_ok_button](pyui.create_ok_button), [create_button](pyui.create_button)