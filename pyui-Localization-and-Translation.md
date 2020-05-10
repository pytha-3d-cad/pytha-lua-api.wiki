The PYTHA software is available in many languages and the Lua Api makes it easy for you to translate your plugins as well.

### First Steps for Translation

If you are a developer, the most important take-away is the following: All strings that will appear in the user interface (i.e. all strings that might be translated) should be written as

```lua
pyloc "This text can be translated" 
pyloc("This text can be translated as well")  -- equivalent syntax
```

e.g. for creating labels in a dialog, use

```lua
dialog:create_label(1, pyloc "Label Caption in my primary language")
```

### What happens next?

Whenever PYTHA executes your plugin, 

## See also