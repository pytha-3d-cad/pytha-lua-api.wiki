Starts a modal section without a dialog window. Within the modal section the plugin reacts to events such as mouse clicks in the scene, timers or animations, until the section is ended.

```lua
pyui.run_modal([caption, description,] init_func, ...)
```

Parameter | Type | Description
---|---|---
`caption` | `string` | Optional: caption shown in the footer while the modal section is active. May be `nil`.
`description` | `string` | Optional: description shown in the footer next to the caption. May be `nil`.
`init_func` | `function` | An initialization function
`...` | `...` | Arbitrary additional parameters that are passed to the initialization function

**Note:** The initialization function is invoked as `init_func(...)` where `...` are the additional parameters from above. It is the place to register the event handlers of [pyux](pyux).

### Return value
None

### Remarks:

The function returns when the modal section is ended with [pyui.end_modal_ok](pyui.end_modal_ok). Ending it with [pyui.end_modal_cancel](pyui.end_modal_cancel), with the right mouse button or by starting another function cancels the plugin: like in [pyui.run_modal_dialog](pyui.run_modal_dialog), an error is raised.

Use [pyui.run_modal_dialog](pyui.run_modal_dialog) if the interaction consists of one dialog only: it starts a modal section and creates the dialog in one step.

If `caption` is omitted or empty, the footer shows the name of the plugin. The two texts require PYTHA V27; in older versions only the form `pyui.run_modal(init_func, ...)` is available.

### Example:

```lua
function main()
    pyui.run_modal(pyloc "Pick parts", pyloc "Click a part, right click to finish", init_picking)
end

function init_picking()
    pyux.set_on_left_click_handler(function(info)
        local part = pyux.identify_part(info.coos_vp)
        if part then
            pyux.highlight_element(part)
        end
    end)
end
```

### See also:

[pyui](pyui), [pyux](pyux), [pyui.run_modal_dialog](pyui.run_modal_dialog), [pyui.end_modal_ok](pyui.end_modal_ok), [pyui.end_modal_cancel](pyui.end_modal_cancel)
