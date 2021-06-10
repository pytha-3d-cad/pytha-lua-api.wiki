Sets the stretch factor for columns which determines how much columns expand when the dialog is wider than their natural width.

```lua
pyui.set_column_stretch(dialog, columns, stretch)
dialog:set_column_stretch(columns, stretch)
```
### Parameters

|| Type | Description |
|---|---|---|
`dialog` | `dialog_handle` | Dialog where the control is created
`column` | `integer` or `{...}` | Column index or table of `integer` column indices
`stretch` | `number` | Stretch factor, default: `1.0`

### Return value
None

## See also
[Control Gallery](pyui-control-gallery), [Dialog Layout](pyui-Dialog-Layout), [equalize_column_widths](pyui.equalize_column_widths), [create_label](pyui.create_label), [create_text_box](pyui.create_text_box)