Change the visibility of a control (hide and show). Note that a hidden control still takes space in the dialog layout.

```lua
pyui.show_control(control [,visibility])
control:show_control([visibility])
```
### Parameters

|| Type | Description |
|---|---|---|
`control ` | `control_handle` | Control handle
`visibility` | `boolean` | Optional: new visibility, default: `true`

### Return value
None

## See also
[Control Gallery](pyui-control-gallery), [enable_control](pyui.enable_control), [set_control_text](pyui.set_control_text), [set_control_checked](pyui.set_control_checked), [create_text_box](pyui.create_text_box), [create_label](pyui.create_label)