Here we link to the functions equivalent to the "Part Tools I" and "Part Tools II" menus in the PYTHA user interface

| PYTHA Function | Lua Api Function |
|----|----|
Delete | [`delete_element`](pytha.delete_element)
Move | [`move_element`](pytha.move_element)
Copy | [`copy_element`](pytha.copy_element)
Rotate | [`rotate_element`](pytha.rotate_element)
Mirror | [`mirror_element`](pytha.mirror_element)
Zoom | [`zoom_element`](pytha.zoom_element)
Stretch | [`stretch_element`](pytha.stretch_element)
Extend | [`extend_element`](pytha.extend_element)
Boolean Union | [`boole_part_union`](pytha.boole_part_union)
Boolean Difference | [`boole_part_difference`](pytha.boole_part_difference)
Boolean Intersection | [`boole_part_intersection`](pytha.boole_part_intersection)
Boolean Template| [`boole_part_template`](pytha.boole_part_template)
Cutting Plane | [`cut_element`](pytha.cut_element)
Faces to Part | [`merge_parts`](pytha.merge_parts)
Silhouette | [`create_silhouette`](pytha.create_silhouette)
Cross-section face | [`create_part_section`](pytha.create_part_section)
Quick Action | [`run_action`](pytha.run_action)

### Analysis:

| Purpose | Lua Api Function |
|----|----|
Compute the silhouette (outline) of a part as 2D loops | [`analyze_part_silhouette`](pytha.analyze_part_silhouette)
Compute the cross-section of a plane-cut part as 2D loops | [`analyze_part_section`](pytha.analyze_part_section)


## See also:

[pytha](pytha), [Parts Functions](pytha-Parts-Functions)