Here we link to the functions belonging to the **Workshop** module of PYTHA, covering CAM machining, joinery generators and edge banding.

> **Note:** These functions require the **Workshop** license. Without it, the call raises an error. You can test for availability beforehand with `check_license_workshop` (or `check_license_edge_banding` for edge banding).

## CAM Machining

| PYTHA Function | Lua Api Function |
|----|----|
Drilling | [`create_cam_drill`](pytha.create_cam_drill)
Groove | [`create_cam_groove`](pytha.create_cam_groove)

## Generators

| PYTHA Function | Lua Api Function |
|----|----|
Dado | [`create_dado`](pytha.create_dado)

## Edge Banding

| PYTHA Function | Lua Api Function |
|----|----|
List edge banding automatics | [`list_edge_banding_automatics`](pytha.list_edge_banding_automatics)
Apply edge banding automatic | [`apply_edge_banding_automatic`](pytha.apply_edge_banding_automatic)

## See also:

[pytha](pytha), [Parts Functions](pytha-Parts-Functions), [Faces Functions](pytha-Faces-Functions), [Part Tools Functions](pytha-Part-Tools-Functions)
