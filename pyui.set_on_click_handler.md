Sets the `on_click` handler function for controls that support this event. The click event is usually invoked when the user clicks (presses and releases a pointing device) on the control.
 
```lua
pyui.set_on_click_handler(control, func)
control:set_on_click_handler(func)
```

Parameter | Type | Description
---|---|---
`control` | `control_handle` | A control handle returned by one of the `pyui.create_xxx` control creation functions
`func` | `function` | A lua function that is invoked for every change event

### Return value
| Type | Description |
|---|---|
`control_handle` | The `control` handle is returned again

### Remarks:
This handler is specific to the current modal environment / dialog and can only be set within a dialog.

The parameters to the `on_click` handler differ slightly depending on the control on which it is used

```lua
function on_click_handler([state])
```

|| Type | Description |
|---|---|---|
`state` | `boolean` | The new state of the control (if applicable)

Some controls pass an index instead: the [droplist button](pyui.create_droplist_button) calls `on_click_handler(index)` with the 1-based index of the chosen option.

A useful pattern is to write the handler function inline

```lua
local text_box = pyui.create_text_box(2)
text_box:set_on_change_handler(function(text)
    -- do something with the new content: text
end)
```


### Version Support:

Minimum PYTHA Version: **V26**


### See also:
[Control Gallery](pyui-Control-Gallery), [set_on_change_handler](pyui.set_on_change_handler), [create_button](pyui.create_button), [create_check_box](pyui.create_check_box), [create_radio_button](pyui.create_radio_button)