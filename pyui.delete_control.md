Remove a control from its dialog.

```lua
pyui.delete_control(control)
control:delete_control()
```
### Parameters

|| Type | Description |
|---|---|---|
`control ` | `control_handle` | Control handle

### Return value
None

## Note

The control handle becomes invalid once the control has been deleted. To hide a control without removing it, use [`hide_control`](pyui.hide_control) instead.

## See also
[Control Gallery](pyui-control-gallery), [hide_control](pyui.hide_control), [show_control](pyui.show_control), [enable_control](pyui.enable_control)
