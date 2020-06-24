A part selector extension creates a button in the pytha part selection user interface. The extension may add to or remove parts from the selection.

Declaration of a part-selector extension in the [`config.xml`](config.xml):

```xml
<extension type="part-selector">
    <entry-point>change_selection</entry-point>
    <caption>Button Caption</caption>
    <description>A short description what this button does.</description>
</extension>
```

The following information can be supplied:
- `entry-point` - (Mandatory) Name of the lua function that is invoked when the user presses the button.
- `caption` - (Mandatory) The text that is displayed on the button. This text is translatable in the .xlif file.
- `description` - A short descriptive text that is displayed when the user hovers over the button with the mouse. This text is translatable in the .xlif file.

The entry-point is invoked with one argument

```lua
change_selection(selection)
```

Parameter | Type | Description
---|---|---
`selection` | `table` | A table of element handles of the selected parts. 

To modify the selection, change the content of the selection table.

There is no return value.

### Note

A useful pattern is to [enumerate all parts](pytha.enumerate_parts):

```lua
for part in pytha.enumerate_parts() do
    if ... then  -- add some condition on the part here
        table.insert(selection, part)
    end
end
```

Or to remove parts from the selection

```lua
for key, part in selection do
   if ... then  -- add some condition on the part here
       selection[key] = nil -- remove the part from the selection
   end
end
```
### See also:

[config.xml](config.xml), [Function Extension](config.xml-Edit-Extension), [Edit Extension](config.xml-Edit-Extension), [Attribute Extension](config.xml-Attribute-Extension), [Element Handles](pytha-Element-Handles), [Anatomy of a Lua Api Plugin](Anatomy-of-a-Lua-Api-Plugin), [Localization and Translation](pyui-Localization-and-Translation)