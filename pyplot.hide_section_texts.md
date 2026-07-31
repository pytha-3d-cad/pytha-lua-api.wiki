Hides the plotted section texts on one or more plot sheets.

Hides the section text markers (the section name labels) of all sections in every detail of the given sheet(s). This is the programmatic counterpart of the "Hide section text" right-click function on a plot sheet, applied to all details and sections of the sheets at once.

```lua
pyplot.hide_section_texts(sheet)
pyplot.hide_section_texts({sheet1, sheet2, ...})
```

Parameter | Type | Description
---|---|---
`sheet` | `element_handle` or `{ element_handle* }` | One or more plot sheet handles

### Return value
Type | Description
---|---
`nil` | No return value

### Example:

```lua
local sheet = pyplot.create_sheet("Sheet 1")
-- ... insert details and sections ...
pyplot.hide_section_texts(sheet)
```

### Remarks:

Only the section text markers on the plot sheets are hidden. The sections themselves and their plotted section views remain unchanged.

The function affects the sections existing at the time of the call. Sections created afterwards are shown as usual.

Hidden section texts can be shown again via the detail's right-click menu on the plot sheet.

### Version Support:

Minimum PYTHA Version: **V27**

## See also:

[pyplot](pyplot), [pyplot.hide_section_lines](pyplot.hide_section_lines), [pyplot.insert_section](pyplot.insert_section), [pytha.create_section](pytha.create_section)
