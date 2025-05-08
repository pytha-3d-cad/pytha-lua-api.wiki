Finds the first xml node inside an xml tree that matches the given location path

```lua
pyio.xml_find(start_element, path) 
```

Parameter | Type | Description
---|---|---
`start_element` | `xml_document` or `xml_element` | The xml node from where to navigate the path
`path` | `string` | Relative path. The syntax allows a subset of XPath 1.0, see below

### Return value
Type | Description
---|---
`xml_element` or `string` or `nil` | The xml node identified by the path can be represented by an `xml_element` or a string. If no matching node can be identified 

### See also:

[pyio](pyio), [pyio.parse_xml_to_tree](pyio.parse_xml_to_tree)
