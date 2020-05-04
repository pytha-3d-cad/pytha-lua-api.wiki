By default, PYHTA uses the currently active coordinate system, i.e. either global XYZ coordinates or a user-defined local coordinate system. Some functions provide an optional parameter that allows to specify u/v/w axes. This optional parameter  has to be given as a table.

Parameter | Value 
---|---
`length` | `number` | Length of the block (in x-direction)
`width` | `number` | Width of the block (in y-direction) 
`height` | `number` | Height of the block (in z-direction)   
`origin` | `{x,y,z}` | Optional: origin point of the block
`options` | `{...}` | Optional: a table that may contain the following options:
`options.u_axis` | `{x,y,z}` | Local coordinate u-axis for the orientation of the block
`options.v_axis` | `{x,y,z}` | Local coordinate v-axis for the orientation of the block


### See also
[pytha.create_block](pytha.create_block)