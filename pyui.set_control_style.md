Sets the display style of a [progress bar](pyui.create_progress_bar). The style selects the color of the bar and is used to signal a warning or an error.

```lua
pyui.set_control_style(control, style)
control:set_control_style(style)
```

Parameter | Type | Description
---|---|---
`control` | `control_handle` | Control handle of a progress bar
`style` | `string` | `"normal"` (default), `"warning"` or `"error"`

### Return value
None

### Remarks:

The function is only available for progress bars. For any other control it raises a Lua error.

### Example:

```lua
local progress = dialog:create_progress_bar({1, 2})
progress:set_control_range(0, 100)
progress:set_control_selection(40)

if failed then
    progress:set_control_style("error")
end
```

### See also:
[Control Gallery](pyui-Control-Gallery), [create_progress_bar](pyui.create_progress_bar), [set_control_range](pyui.set_control_range), [set_control_selection](pyui.set_control_selection)
