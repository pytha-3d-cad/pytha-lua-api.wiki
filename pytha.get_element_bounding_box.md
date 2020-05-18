Gets the axis-aligned bounding box coordinates for a single element or a table of elements.

```lua
pytha.get_element_bounding_box(element [,options]) 
```

Parameter | Type | Description
---|---|---
`element` | `element_handle` or `{...}` | A single element handle or a table of element handles
`options` | `{...}` | Optional: reserved for future use

### Return value
Type | Description
---|---
`{{x,y,z},{x,y,z}}` | A table with two point coordinates: the minimal x/y/z coordinates and the maximal x/y//z coordinates

### Remarks
The function will calculate the total bounding box for `element`, including the reference points. 

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles),  [create_element_ref_point](pytha.create_element_ref_point)
