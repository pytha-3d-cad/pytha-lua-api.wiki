Create an placeholder dialog item. This function can be used to space values in a dialog.

```lua
pyui.create_empty(dialog, col_spec [,text [, options]])
dialog:create_empty(col_spec [,text [, options]])
```

Parameter | Type | Description
---|---|---
`dialog` | `dialog_handle` | Dialog where the control is created
`col_spec` | `integer` or `{first, last}` | Index of the column or specification of the column-span, where the empty control is placed
`text` | `string` | Not used. Pass `nil` if options follow.
`options` | `{...}` | Table of options

### Options

- `insert_after`: Optional `control_handle` of the same dialog. The new control is placed directly behind that control instead of at the end of the layout - see [Dialog Layout](pyui-Dialog-Layout).

### Return value
Type | Description
---|---
`control_handle` | A handle to the newly created control

### Remarks:
To align a row of elements the use of [pyui.create_align](pyui.create_align) is preferred.

### See also:
[Control Gallery](pyui-Control-Gallery), [create_ok_button](pyui.create_ok_button), [create_cancel_button](pyui.create_cancel_button), [create_align](pyui.create_align)