Sets the checked-state of a control (for those controls that have a check state). 

```lua
pyui.set_control_checked(control ,text)
control:set_control_checked(text)
```
### Parameters

|| Type | Description |
|---|---|---|
`control ` | `control_handle` | Control handle
`state` | `string` or `boolean` | New checked state: `true`, `false` or `"checked"`, `"unchecked"`, `"indeterminate"`

### Return value
None

## Note

The on_change handler is not invoked when the text is changed programmatically with this function.

## See also
[Control Gallery](pyui-control-gallery), [set_control_text](pyui.set_control_text), [set_control_selection](pyui.set_control_selection), [set_on_click_handler](pyui.set_on_click_handler), [create_check_box](pyui.create_check_box), [create_radio_button](pyui.create_radio_button)