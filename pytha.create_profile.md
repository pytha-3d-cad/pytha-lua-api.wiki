Creates a straight or rounded profile in PYTHA as new part. It uses an element handle to a face-part (e.g. a [polygon](pytha.create_polygon)) as its cross section.

Similar to the `Parts -> Profile` function in the PYTHA user interface.

```lua
pytha.create_profile(base_part, height [,options])
```

Parameter | Type | Description
---|---|---
`base_part` | `element_handle` | The face (or faces) in the base part is used as the cross section of the profile.
`height` | `number` | Height of the profile, perpendicular to the face orientation.
`options` | `{...}` | Optional table with profile settings and common element options such as name, material or pen.

### Options

Option | Type | Description
---|---|---
`type` | `string` | Optional profile type. Use `"rounded"` for a rounded profile. If omitted, a straight profile is created.
`bottom_radius` | `number` | Radius at the bottom side of a rounded profile. Required when `type = "rounded"`.
`top_radius` | `number` | Optional radius at the top side of a rounded profile. If omitted, `bottom_radius` is used.
`bottom_segments` | `integer` | Optional number of arc segments at the bottom side of a rounded profile.
`top_segments` | `integer` | Optional number of arc segments at the top side of a rounded profile.
`height_segments` | `integer` | Optional number of segments over the profile height.
`angle` | `number` | Optional angle for the rounded profile.

### Return value

Type | Description
---|---
`{element_handle, ...}` | A table containing the element handles of the newly created parts. Often it is just one element.

### Example:

```lua
local profiles = pytha.create_profile(base_part, 120)
```

```lua
local rounded_profiles = pytha.create_profile(base_part, 120, {
    type = "rounded",
    bottom_radius = 10,
    top_radius = 10,
    bottom_segments = 8,
    top_segments = 8,
    height_segments = 1,
    angle = 90
})
```

### Remarks:

- The `base_part` is not deleted.
- A positive `height` extrudes along the face normal of `base_part`. A polygon defined clockwise therefore grows in the opposite direction of one defined counter-clockwise, see [Face orientation and normals](pytha-Axes-and-Directions#face-orientation-and-normals).
- If `base_part` contains multiple faces, profiles over all faces will be created.
- For modulated cross sections, use [`pytha.create_modulated_profile`](pytha.create_modulated_profile).

### Version Support:

Minimum PYTHA Version: **V26**

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles), [create_modulated_profile](pytha.create_modulated_profile), [create_block](pytha.create_block), [create_cylinder](pytha.create_cylinder), [create_sweep](pytha.create_sweep)
