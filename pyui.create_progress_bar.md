Create a progress bar that shows how far a longer operation has advanced.

```lua
pyui.create_progress_bar(dialog, col_spec [,text [, options]])
dialog:create_progress_bar(col_spec [,text [, options]])
```

Parameter | Type | Description
---|---|---
`dialog` | `dialog_handle` | Dialog where the control is created
`col_spec` | `integer` or `{first, last}` | Index of the column or specification of the column-span, where the control is placed.
`text` | `string` | Not used. Pass `nil` if options follow.
`options` | `{...}` | Table of options

### Options

- `insert_after`: Optional `control_handle` of the same dialog. The new control is placed directly behind that control instead of at the end of the layout - see [Dialog Layout](pyui-Dialog-Layout).

### Return value
Type | Description
---|---
`control_handle` | A handle to the newly created control

### Remarks:

Use [set_control_range](pyui.set_control_range) to define the range of the bar and [set_control_selection](pyui.set_control_selection) to set its current position within that range. [set_control_style](pyui.set_control_style) switches the color of the bar to signal a warning or an error.

The progress bar only displays a value; it has no event handlers.

### Example:

```lua
local progress = dialog:create_progress_bar({1, 2})
progress:set_control_range(0, #parts)

for i, part in ipairs(parts) do
    -- ... process part
    progress:set_control_selection(i)
end
```

### See also:
[Control Gallery](pyui-Control-Gallery), [set_control_range](pyui.set_control_range), [set_control_selection](pyui.set_control_selection), [set_control_style](pyui.set_control_style)
