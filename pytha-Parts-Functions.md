Here we link to the functions equivalent to the "Parts" in the PYTHA user interface

| PYTHA Function | Lua Api Function |
|----|----|
Block | [`create_block`](pytha.create_block)
Cylinder | [`create_cylinder`](pytha.create_cylinder)
Sphere | [`create_sphere`](pytha.create_sphere)
Cone | [`create_cylinder`](pytha.create_cylinder) (with `options.radius_top = 0`)
Profile | [`create_profile`](pytha.create_profile)
Sweep| [`create_sweep`](pytha.create_sweep)

Additionally, it is possible to import a .pyo file with [`import_pyo`](pytha.import_pyo).

## See also:

[pytha](pytha), [Faces Functions](pytha-Faces-Functions), [Edges Functions](pytha-Edges-Functions), [Part Tools Functions](pytha-Part-Tools-Functions)