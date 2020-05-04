By default, PYHTA uses the currently active coordinate system, i.e. either global XYZ coordinates or a user-defined local coordinate system. Some functions provide an optional parameter specifying u/v/w axes. These axes overwrite the active coordinate system in the function scope and allow for arbitrary positioning in space.
The optional parameter  has to be given as a table.

Key/Value | Allowed input | Description
---|---|---
`Key` | `u_axis`, `v_axis`, `w_axis` | Specifying the axes with a string key
`Value` | `x`, `y`, `z`, `-x`, `-y`, `-z`, | Corresponding to unit vectors in the according direction
`Value` | `number` | Height of the block (in z-direction)   
`origin` | `{x,y,z}` | Optional: origin point of the block
`options` | `{...}` | Optional: a table that may contain the following options:
`options.u_axis` | `{x,y,z}` | Local coordinate u-axis for the orientation of the block
`options.v_axis` | `{x,y,z}` | Local coordinate v-axis for the orientation of the block

### Example
```lua
pytha.create_block(length, width, height, origin, {u_axis = {1,1,0}, v_axis = 'z'}) 
```

### See also
[pytha.create_block](pytha.create_block)