Create a caption, a heading-style label used to title a section or a group of controls in a dialog.

```lua
pyui.create_caption(dialog, col_spec [,text [, options]])
dialog:create_caption(col_spec [,text [, options]])
```
### Parameters

|| Type | Description |
|---|---|---|
`dialog` | `dialog_handle` | Dialog where the control is created
`col_spec` | `integer` or `{first, last}` | Index of the column or specification of the column-span, where the control is placed.
`text` | `string` | Optional: The caption text
`options` | `{...}` | Table of options

### Options

- `insert_after`: Optional `control_handle` of the same dialog. The new control is placed directly behind that control instead of at the end of the layout - see [Dialog Layout](pyui-Dialog-Layout).

### Return value
Type | Description
---|---
`control_handle` | A handle to the newly created control

## Note

Use [`set_control_text`](pyui.set_control_text) to change the caption text later.

## See also
[Control Gallery](pyui-Control-Gallery), [set_control_text](pyui.set_control_text), [create_label](pyui.create_label), [create_standalone_label](pyui.create_standalone_label), [create_group_box](pyui.create_group_box)
