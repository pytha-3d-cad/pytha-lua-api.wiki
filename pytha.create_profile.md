Creates a profile (mathematically a [straight prism](https://en.wikipedia.org/wiki/Prism_(geometry))) in PYTHA as new part. It uses an element handle to a face-part (e.g. a [poly_face](pytha-Element-Handles)) as its cross section.

Similar to the `Parts -> Profile` function in the PYTHA user interface.

```lua
pytha.create_profile(base_part, height [,options]) 
```

Parameter | Type | Description
---|---|---
`base_part` | `element_handle` | The face (or faces) in the base part is used as the cross section of the profile
`height` | `number` | Height of the profile, perpendicular to the face orientation
`options` | `{...}` | Optional: a table that may contain the following options:

### Return value
Type | Description
---|---
`element_handle` | An element handle of the newly created part. If multiple parts are created, the return value will be a table of element handles.


### Additional information
The `base_part` is not deleted.
If `base_part` contains multiple faces, profiles over all faces will be created.

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles)