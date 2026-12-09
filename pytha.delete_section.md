Deletes one or more sections.

```lua
pytha.delete_section(section)
pytha.delete_section({section1, section2, ...})
```

Parameter | Type | Description
---|---|---
`section` | `element_handle` or `{ element_handle* }` | One or more section handles

### Return value
Type | Description
---|---
`nil` | No return value

### Remarks:

The function deletes the specified sections.

Deletion also removes section-related generated parts.

### Version Support:

Minimum PYTHA Version: **V26**

### See also:

[pytha.create_section](pytha.create_section), [pytha.update_section](pytha.update_section)
