Here we link to the functions belonging to the **Workshop** module of PYTHA, covering CAM machining, joinery generators and edge banding.

> **Note:** These functions require the **Workshop** license. Without it, the call raises an error. You can test for availability beforehand with [`check_license_workshop`](pytha.check_license_workshop) (or [`check_license_edge_banding`](pytha.check_license_edge_banding) for edge banding). [`check_license_nesting`](pytha.check_license_nesting) and [`check_license_factory`](pytha.check_license_factory) test for the Nesting and Factory licenses.

## CAM Machining

| PYTHA Function | Lua Api Function |
|----|----|
Drilling | [`create_cam_drill`](pytha.create_cam_drill)
Groove | [`create_cam_groove`](pytha.create_cam_groove)

Whether a part carries CAM machining information rather than being regular CAD geometry can be queried with [`is_part_cam_machining`](pytha.is_part_cam_machining).

## Generators

| PYTHA Function | Lua Api Function |
|----|----|
Dado | [`create_dado`](pytha.create_dado)

## Edge Banding

| PYTHA Function | Lua Api Function |
|----|----|
List edge banding automatics | [`list_edge_banding_automatics`](pytha.list_edge_banding_automatics)
Apply edge banding automatic | [`apply_edge_banding_automatic`](pytha.apply_edge_banding_automatic)
Assign edge banding | [`apply_edge_banding`](pytha.apply_edge_banding)
Remove edge banding | [`remove_edge_banding`](pytha.remove_edge_banding)

## Directions

| PYTHA Function | Lua Api Function |
|----|----|
Grain direction | [`set_grain_direction`](pytha.set_grain_direction) and [`remove_grain_direction`](pytha.remove_grain_direction)
X axis | [`set_x_axis_direction`](pytha.set_x_axis_direction) and [`remove_x_axis_direction`](pytha.remove_x_axis_direction)

Single edges are addressed by the coordinates of their end points, see [Edge Specification](pytha-Edge-Specification).

## See also:

[pytha](pytha), [Edge Specification](pytha-Edge-Specification), [Parts Functions](pytha-Parts-Functions), [Faces Functions](pytha-Faces-Functions), [Part Tools Functions](pytha-Part-Tools-Functions)
