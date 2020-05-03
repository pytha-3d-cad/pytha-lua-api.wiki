```lua
function main()
	local data = {
		width = 500.,
		depth = 400.,
		height = 300.,
		name = "Box"
	}
	
	recreate_geometry(data)
	
	pyui.run_modal_dialog(test_dialog, data)
end

function test_dialog(dialog, data)
	dialog:set_window_title("My Box")
	
	local label1 = dialog:create_label_left(1, "Width")
	local width = dialog:create_text_box(2, pyui.format_length(data.width))
	local label2 = dialog:create_label_left(1, "Height")
	local height = dialog:create_text_box(2, pyui.format_length(data.height))
	local label3 = dialog:create_label_left(1, "Depth")
	local depth = dialog:create_text_box(2, pyui.format_length(data.depth))
	local label4 = dialog:create_label_top({1,2}, "Name")
	local name = dialog:create_text_box({1,2}, data.name)
	local ok = dialog:create_ok_button(1)
	local cancel = dialog:create_cancel_button(2)
	
	width:set_on_change_handler(function(text)
		data.width = pyui.parse_length(text)
		recreate_geometry(data)
	end)
	
	height:set_on_change_handler(function(text)
		data.height = pyui.parse_length(text)
		recreate_geometry(data)
	end)
	
	depth:set_on_change_handler(function(text)
		data.depth = pyui.parse_length(text)
		recreate_geometry(data)
	end)

	name:set_on_click_handler(function(state)
		data.door_rh = state
		recreate_geometry(data)
	end)
	
end


function recreate_geometry(data)
 ... -- This tutorial is concerned with the dialog itself, so the geometry creation routine is not included
end
```