Hide a control. A hidden control still takes up space in the dialog layout. This is the counterpart of [`show_control`](pyui.show_control).

```lua
pyui.hide_control(control [,visibility])
control:hide_control([visibility])
```
### Parameters

|| Type | Description |
|---|---|---|
`control ` | `control_handle` | Control handle
`visibility` | `boolean` | Optional: new visibility, default: `false`

### Return value
None

## See also
[Control Gallery](pyui-control-gallery), [show_control](pyui.show_control), [enable_control](pyui.enable_control), [disable_control](pyui.disable_control), [delete_control](pyui.delete_control)
