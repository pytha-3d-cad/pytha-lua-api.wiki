Sets whether a control is laid out as related to the control below it. This influences how the automatic dialog layout groups and spaces the two controls (see [Dialog Layout](pyui-Dialog-Layout)).

```lua
pyui.set_control_related_below(control [,related])
control:set_control_related_below([related])
```
### Parameters

|| Type | Description |
|---|---|---|
`control ` | `control_handle` | Control handle
`related` | `boolean` | Optional: whether the control is related to its neighbour below, default: `true`

### Return value
None

## See also
[Control Gallery](pyui-Control-Gallery), [Dialog Layout](pyui-Dialog-Layout), [set_control_related_right](pyui.set_control_related_right), [equalize_column_widths](pyui.equalize_column_widths)
