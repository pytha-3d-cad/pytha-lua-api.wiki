By default, PYTHA uses the currently active coordinate system, i.e. either global XYZ coordinates or a user-defined local coordinate system. Some functions provide an optional parameter specifying u/v/w axes. These axes overwrite the active coordinate system in the function scope and allow for arbitrary positioning in space.

## Specifying coordinate systems / axes

The optional parameter  has to be given as a table.

Key/Value | Allowed input | Description
---|---|---
`Key` | `u_axis`, `v_axis`, `w_axis` | Specifying the axes with a string key
`Value` | `"x"`, `"y"`, `"z"`, `"-x"`, `"-y"`, `"-z"`, | Corresponding to unit vectors in the according direction
`Value` | `{x,y,z}` | Any directional vector

All vectors will be converted into a right-handed orthonormal coordinate system. Therefore, specifying two vectors results in a well defined orientation and the following example is a valid coordinate system.

### Example
```lua
pytha.create_block(length, width, height, origin, {u_axis = {1,1,0}, v_axis = 'z'}) 
```


### See also
[pytha.create_block](pytha.create_block)