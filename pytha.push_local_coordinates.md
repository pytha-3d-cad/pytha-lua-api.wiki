Activates a coordinate transformation to a local coordinate system `{x,y,z} -> {u,v,w}`.

Similar to the `Environment -> Local coo system` function in the PYTHA user interface.

```lua
pytha.push_local_coordinates(origin, axis) 
```

Parameter | Type | Description
---|---|---
`origin` | `{x,y,z}` | Origin of the local coordinate system
`axis` | `{...}` | A table that may contain the following options:
`axis.u_axis` | `{x,y,z}` | u-axis of the local coordinate system
`axis.v_axis` | `{x,y,z}` | v-axis of the local coordinate system
`axis.w_axis` | `{x,y,z}` | w-axis of the local coordinate system

Each local coordinate system has to be deactivated by `pytha.pop_local_coordinates`.

Multiple local coordinate systems can be nested. `origin` and `axis` always refer to the currently active coordinate system.

### See also:

[pytha](pytha), [Axes and directions](Axes-and-directions), [pop_local_coordinates](pytha.pop_local_coordinates)
