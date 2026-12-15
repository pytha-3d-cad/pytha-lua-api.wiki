Here we link to the functions equivalent to the "Attributes" menu in the PYTHA user interface. These functions mostly work on both parts and groups.

| PYTHA Function | Lua Api Function |
|----|----|
Set Attributes | [`set_element_attributes`](pytha.set_element_attributes). Works for any [Attribute](pytha-Attributes)
Get Attributes | [`get_element_attribute`](pytha.get_element_attribute). Works for any [Attribute](pytha-Attributes)
Get Attribute List Values | [`get_attribute_list_values`](pytha.get_attribute_list_values)
Find by Attribute | [`find_by_attribute`](pytha.find_by_attribute)
Set Name | [`set_element_name`](pytha.set_element_name)
Set Layer | [`set_element_layer`](pytha.set_element_layer)
Set Pen | [`set_element_pen`](pytha.set_element_pen)
Set Linetype | [`set_element_linetype`](pytha.set_element_linetype)
Set Material | [`set_element_material`](pytha.set_element_material)
Get Material | [`get_element_material`](pytha.get_element_material) (V27)
Set History | [`set_element_history`](pytha.set_element_history)
Get History | [`get_element_history`](pytha.get_element_history)
Get User Variable | [`get_user_variable`](pytha.get_user_variable)
Set User Variable | [`set_user_variable`](pytha.set_user_variable)
Create Reference Point | [`create_element_ref_point`](pytha.create_element_ref_point)
Get Reference Point Coordinates | [`get_element_ref_point_coordinates`](pytha.get_element_ref_point_coordinates)
Get Bounding Box | [`get_element_bounding_box`](pytha.get_element_bounding_box)
Get Volume | [`get_element_volume`](pytha.get_element_volume)
Group | [`create_group`](pytha.create_group), or [`set_element_group`](pytha.set_element_group) to add elements to an existing group
Ungroup | [`dissolve_group`](pytha.dissolve_group)
Edit Group: Keep closed | [`get_group_closed`](pytha.get_group_closed) and [`set_group_closed`](pytha.set_group_closed)
Edit Group: In parts list | [`get_group_parts_list_mode`](pytha.get_group_parts_list_mode) and [`set_group_parts_list_mode`](pytha.set_group_parts_list_mode) (V27)
NGO Define | [`create_ngo`](pytha.create_ngo)
Get Group Replace Properties | [`get_group_replace_properties`](pytha.get_group_replace_properties)
Set Group Replace Properties | [`set_group_replace_properties`](pytha.set_group_replace_properties)
Get Group Angle | [`get_group_angle`](pytha.get_group_angle)
Set Group Angle | [`set_group_angle`](pytha.set_group_angle)



## See also:

[pytha](pytha), [Parts Functions](pytha-Parts-Functions), [Groups](pytha-Groups), [Attributes](pytha-Attributes)