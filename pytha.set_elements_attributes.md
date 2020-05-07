Assigns a table of attributes to a single element or a table of elements.

Similar to the `Attributes -> Attribute Dialog` function in the PYTHA user interface.

```lua
pytha.set_elements_attributes(element, attributes) 
```

Parameter | Type | Description
---|---|---
`element` | `element_handle` or `{...}` | A single element handle or a table of element handles
`attributes` | `{...}` | Table of attributes with the `key` as the attribute specifier and the `value` as the attribute value

The keys of the `attributes` table must be one of the following:
Key | Description
---|---
`"name"` | Element name. Equivalent to [set_element_name](pytha.set_element_name)
`"article_no"` | Article number
`"description"` | Arbitrary description
`"price"` | Unit price
`"user_attri1"` | Customizable attribute
`"user_attri2"` | Customizable attribute
`"user_attri3"` | Customizable attribute
`"user_attri4"` | Customizable attribute
`"user_attri5"` | Customizable attribute
`"user_attri6"` | Customizable attribute
`"position_no"` | Position number for technical drawings
`"construction_type"` | Construction type
`"action_string"` | String defining actions of an element. Please refer to the PYTHA Manual for a full description
`"material"` | Rendering material of an element. Equivalent to [set_element_material](pytha.set_element_material) 
`"core_material"` | Core material of an element, e.g. of a coated board
`"smoothness_angle"` | Critical angle below which segments will be smoothed in the graphics. 
`"layer"` | Layer of an element. Equivalent to [set_element_layer](pytha.set_element_layer) 

### See also:

[pytha](pytha), [element handles](pytha-Element-Handles), [set_element_name](pytha.set_element_name), [set_element_material](pytha.set_element_material), [set_element_layer](pytha.set_element_layer) 
