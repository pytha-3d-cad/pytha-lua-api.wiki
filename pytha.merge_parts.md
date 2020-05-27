Merges single parts into one part.

Similar to the `Part tools II -> Melt -> Faces to part` function in the PYTHA user interface.

```lua
pytha.merge_parts(elements [,options]]) 
```

Parameter | Type | Description
---|---|---
`elements ` | `element_handle` | A single element or a table of elements
`options` | `{...}` | Optional: a table that may contain the following options:

### Return value
Type | Description
---|---
`element_handle` | An element handle of the newly created part

### Remarks:
This function can be used to combine single faces (e.g. [polygons](pytha.create_polygon)) to one part. In contrast to the [boolean](pytha.boole_part_union) functions, it does not affect the geometry of the involved parts but works only on the topology. 


### See also:

[pytha](pytha), [element handles](pytha-Element-Handles), [boole_part_union](pytha.boole_part_union)
