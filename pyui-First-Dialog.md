This is a small example showcasing, how easy it is to create a small interactive plugin with a dialog

```lua
function main()
    local data = {size = 500., name = "Box"}
	
    recreate_geometry(data) -- Create the box already
	
    -- Display the dialog. cube_dialog() is the initialization function and
    pyui.run_modal_dialog(cube_dialog, data) 
end
```

Here comes the dialog function which creates the controls and hooks them up to the geometry creation logic.

```lua
function cube_dialog(dialog, data)
    dialog:set_window_title("My Cube")

```
Usually, you want to set a custom window title.

Now we create the controls.
```lua
    local label1 = dialog:create_label_left(1, "Size")
    local size = dialog:create_text_box(2, pyui.format_length(data.size))
    local label2 = dialog:create_label_top({1,2}, "Name")
    local name = dialog:create_text_box({1,2}, data.name)
    local ok = dialog:create_ok_button(1)
    local cancel = dialog:create_cancel_button(2)
```

The resulting layout looks like this:

Now we connect the control handlers. We react interactively to changes in the user input, because this gives a much superior user experience compared to evaluating the form only when the user presses Ok.

```lua
    size:set_on_change_handler(function(text)
        data.size = pyui.parse_length(text)
        recreate_geometry(data)
    end)
	
    name:set_on_change_handler(function(text)
        data.name = text
        recreate_geometry(data)
    end)
```

And thet was it for the dialog initialization function.

```lua
end


function recreate_geometry(data)
    -- This tutorial is concerned with the dialog itself, so the geometry creation routine is not included
    ... 
end
```