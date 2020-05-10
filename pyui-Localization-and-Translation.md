The PYTHA software is available in many languages and the Lua Api makes it easy for you to translate your plugins as well.

### First Steps for Translation

If you are a developer, the most important take-away is the following: All strings that will appear in the user interface (i.e. all strings that might be translated) should be written as `pyloc "This text can be translated!" ` or (equivalently) `pyloc("This text can be translated as well!") `.

So when you create a label in a dialog, you should always write the text as

```lua
dialog:create_label(1, pyloc "Label Caption in my primary language")
```

### What happens next?

Whenever PYTHA executes your plugin, it collects all `pyloc` strings from your source code and creates a translation base file named `plugin-name.base.xlf`.

## See also