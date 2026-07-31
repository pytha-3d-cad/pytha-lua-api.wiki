Disable a control, so that it is displayed as greyed-out and the user cannot interact with it. This is the counterpart of [`enable_control`](pyui.enable_control).

```lua
pyui.disable_control(control [,enabled])
control:disable_control([enabled])
```
### Parameters

|| Type | Description |
|---|---|---|
`control ` | `control_handle` | Control handle
`enabled` | `boolean` | Optional: new enabled-state, default: `false`

### Return value
None

## See also
[Control Gallery](pyui-Control-Gallery), [enable_control](pyui.enable_control), [show_control](pyui.show_control), [hide_control](pyui.hide_control), [set_control_text](pyui.set_control_text)
