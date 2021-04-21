The PYTHA attributes can be accessed by their attribute ID.

ID | Description
---|---
`name` | Element name. Equivalent to [set_element_name](pytha.set_element_name)
`article_no` | Article number
`description` | Arbitrary description
`pen` | Drawing pen
`linetype` | Drawing linetype
`price` | Unit price
`user_attri1` | Customizable attribute
`user_attri2` | Customizable attribute
`user_attri3` | Customizable attribute
`user_attri4` | Customizable attribute
`user_attri5` | Customizable attribute
`user_attri6` | Customizable attribute
`position_no` | Position number for technical drawings
`construction_type` | Construction type
`action_string` | String defining actions of an element. Please refer to the PYTHA Manual for a full description
`material-path` | Rendering material of an element. Equivalent to [set_element_material](pytha.set_element_material) 
`core_material` | Core material of an element, e.g. of a coated board
`smoothness_angle` | Critical angle below which segments will be smoothed in the graphics. 
`layer` | Layer of an element. Equivalent to [set_element_layer](pytha.set_element_layer) 
`plugin guid/attribute-id` | A plugin [attribute](config.xml-Attribute-Extension) ID.

To access a plugin [attribute](config.xml-Attribute-Extension) defined in the same plugin the plugin guid can be omitted.



### See also:

[config.xml](config.xml), [xml-Attribute-Extension](config.xml-Attribute-Extension), [Attributes Functions](pytha-Attributes-Functions), 
