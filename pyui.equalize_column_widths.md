Ensures that the layout procedure assigns equal widths to a set of columns in the dialog layout.

```lua
pyui.equalize_column_widths(dialog, columns)
dialog:equalize_column_widths(columns)
```
### Parameters

|| Type | Description |
|---|---|---|
`dialog` | `dialog_handle` | Dialog where the control is created
`columns` | `{...}` | Table of `integer` column indices


### Return value
None

## See also
[Control Gallery](pyui-Control-Gallery), [Dialog Layout](pyui-Dialog-Layout), [set_column_stretch](pyui.set_column_stretch), [create_label](pyui.create_label), [create_text_box](pyui.create_text_box)