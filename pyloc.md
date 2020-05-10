Mark a string as translatable / fetch the translated string. Please read [this tutorial](pyui-Localization-and-Translation) to understand the workings of the translation mechanism.

```lua
pyloc "This string can be translated"
pyloc(This string can be translated as well")
```

Note that the parameter of pyloc must be a literal string. So the following would NOT work in practice

```lua
function test()
   return "This string cannot be translated!"
end
pyloc(test())
```

because the string will NOT appear in the translation base file. You should instead write:

```lua
function test()
   return pyloc("This string can be translated!")
end
test()
```



