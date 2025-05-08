Finds the first xml node inside an xml tree that matches the given location path

```lua
pyio.xml_find(start_element, path) 
start_element:xml_find(path) 
```

Parameter | Type | Description
---|---|---
`start_element` | `xml_document` or `xml_element` | The xml node from where to navigate the path
`path` | `string` | Relative path. The syntax allows a subset of XPath 1.0, see below

### Return value
Type | Description
---|---
`xml_element` or `string` or `nil` | Depending which type of xml node is identified by the path, the function may return an `xml_element` or a string. If there's no match, it returns `nil`

### See also:

[pyio](pyio), [pyio.parse_xml_to_tree](pyio.parse_xml_to_tree)
