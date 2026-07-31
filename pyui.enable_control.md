Change the enabled / disable or active / inactive state of a control. disabled controls are displayed as greyed-out and the user cannot interact with them. 

```lua
pyui.enable_control(control [,enabled])
control:enable_control([enabled])
```
### Parameters

|| Type | Description |
|---|---|---|
`control ` | `control_handle` | Control handle
`enabled` | `boolean` | Optional: new enabled-state, default: `true`

### Return value
None

## See also
[Control Gallery](pyui-Control-Gallery), [show_control](pyui.show_control), [set_control_text](pyui.set_control_text), [set_control_checked](pyui.set_control_checked), [create_text_box](pyui.create_text_box), [create_label](pyui.create_label)