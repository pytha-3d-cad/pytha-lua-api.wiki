Aligns all following items for the specified columns in one row. 

```lua
pyui.create_align(dialog, col_spec [,text [, options]])
dialog:create_align(col_spec [,text [, options]])
```

Parameter | Type | Description
---|---|---
`dialog` | `dialog_handle` | Dialog where the control is created
`col_spec` | `{first, last}` | Specification of the column-span that will be aligned
`text` | `string` | Not used. Pass `nil` if options follow.
`options` | `{...}` | Table of options

### Options

- `insert_after`: Optional `control_handle` of the same dialog. The new control is placed directly behind that control instead of at the end of the layout - see [Dialog Layout](pyui-Dialog-Layout).

### Return value
Type | Description
---|---
`control_handle` | A handle to the newly created control


### See also:
[Control Gallery](pyui-Control-Gallery), [create_empty](pyui.create_empty)