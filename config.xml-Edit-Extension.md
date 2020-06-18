An edit extension is invoked when the user right-clicks on a part and selected "Edit". In order for the an edit extension to be invoked, the part (or one of its parent groups) must have a history that has been set by the same plugin with a call to [`pytha.set_element_history`](pytha.set_element_history). The `id` parameter to this function must match the `id` of the edit extension (see below).

Declaration of as edit extension in the `config.xml`:

```xml
<extension type="edit">
    <id>history-id</id>
    <entry-point>edit</entry-point>
</extension>
```

The function defined as `entry-point` will be invoked with one parameter

`function edit(element)`


The following information can be supplied:
- `entry-point` - (Mandatory) Name of the lua function that is invoked when the user presses the button.
- `caption` - (Mandatory) The text that is displayed on the button. This text is translatable in the .xlif file.
- `description` - A short descriptive text that is displayed when the user hovers over the button with the mouse. This text is translatable in the .xlif file.
- `help-file` - The name of a help file (should be .html or .pdf or .txt). This file is opened when the user right-clicks on the button and invokes help. This name of the file is translatable in the .xlif file if separate help files are supplied for different languages.

### See also:

[config.xml](config.xml), [Edit Extension](config.xml-Edit-Extension), [Attribute Extension](config.xml-Attribute-Extension), [Anatomy of a Lua Api Plugin](Anatomy-of-a-Lua-Api-Plugin), [Localization and Translation](pyui-Localization-and-Translation)