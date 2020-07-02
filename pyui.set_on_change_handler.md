Sets the `on_change` handler for controls that support it. The change event is usually invoked when the user changes the content of a control.
 
```lua
pyui.set_on_change_handler(control, func)
control:set_on_change_handler(func)
```
### Parameters

|| Type | Description |
|---|---|---|
`control` | `control_handle` | A control handle returned by one of the `pyui.create_xxx` control creation functions
`func` | `function` | A lua function that is invoked for every change event

### Return value
| Type | Description |
|---|---|
`control_handle` | The `control` handle is returned again

## Note

A useful pattern is to write the handler function inline

```lua
local text_box = pyui.create_text_box(2)
text_box:set_on_change_handler(function(text)
    -- do something with the new content: text
end)
```

## See also
[Control Gallery](pyui-control-gallery), [insert_control_item](pyui.insert_control_item), [set_control_selection](pyui.set_control_selection), [set_on_change_handler](pyui.set_on_change_handler), [create_radio_button](pyui.create_radio_button), [create_combo_box](pyui.create_combo_box)