Mark a string as translatable / fetch the translated string. Please read [this tutorial](pyui-Localization-and-Translation) to understand how to translate your plugin.

```lua
pyloc(translatable_string)
```

often written as 

```lua
pyloc "This string can be translated!"
```

Parameter | Type | Description
---|---|---
`translatable_string` | `literal_string` | String that might need translation

### Return value
Type | Description
---|---
`string` | The translated string. If no translation is found in the current language, then `translatable_string` is returned directly.

Note that the parameter of pyloc must be a **literal string**, i.e. a string written with quotation marks in the source file. So the following would NOT work in practice

```lua
function test()
   return "This string cannot be translated!"
end
pyloc(test())
```

because the parameter of pyloc is a function call and not a literal string. In this case, the string will NOT appear in the translation base file. You should instead write:

```lua
function test()
   return pyloc "This string can be translated!"
end
test()
```

### Advanced Syntax

If you have to change the original text and do not want to break existing translations, then use one of the following syntax variations:

```lua
pyloc(translatable_string, original_string)
pyloc(translatable_string, translation_id)
```


Parameter | Type | Description
---|---|---
`translatable_string` | `string` | Newest version of the string that needs to be translated
`original_string` | `string` | Original version of the string to be translated (the hash of this string is used as the id in the xliff file)
`translation_id` | `integer` | Explicit unique `unit@id` to be used in the xliff file (recommended only for experienced programmers)



### See also:

[pyui](pyui), [Localization and Translation](pyui-Localization-and-Translation)



