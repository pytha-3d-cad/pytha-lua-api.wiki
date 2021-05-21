Sets the text of a control (for those controls that display text). 

```lua
pyui.set_control_text(control, text)
control:set_control_text(text)
```
### Parameters

|| Type | Description |
|---|---|---|
`control ` | `control_handle` | Control handle
`text` | `string` | Text-content of the control

### Return value
None

## Note

The on_change handler is not invoked when the text is changed programmatically with this function.

## See also
[Control Gallery](pyui-control-gallery), [set_control_selection](pyui.set_control_selection), [set_on_change_handler](pyui.set_on_change_handler), [create_text_box](pyui.create_text_box), [create_label](pyui.create_label)