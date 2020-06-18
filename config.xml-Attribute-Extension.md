An attribute extension is invoked when PYTHA calculates an attribute for an element. This may occur in the parts list, in the attributes dialog, etc.

Declaration of an attribute extension in the `config.xml`:

```xml
<extension type="attribute">
    <id>attribute-id</id>
    <entry-point>eval</entry-point>
</extension>
```

The function defined as `entry-point` will be invoked with one parameter

```lua
eval(element)
```

Parameter | Type | Description
---|---|---
`element` | `element_handle` | Element handle of the element that contains the history information.


### See also:

[config.xml](config.xml), [Function Extension](config.xml-Function-Extension), [Edit Extension](config.xml-Edit-Extension), [Anatomy of a Lua Api Plugin](Anatomy-of-a-Lua-Api-Plugin), [Localization and Translation](pyui-Localization-and-Translation), [Element Handles](pytha-Element-Handles)