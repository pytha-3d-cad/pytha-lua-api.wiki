The PYTHA software is available in many languages and the Lua Api makes it easy for you to translate your plugins as well.

### First Steps for Translation

If you are a developer, the most important take-away is the following: All strings that will appear in the user interface (i.e. all strings that might be translated) should be written as `pyloc "This text can be translated!" ` or (equivalently) `pyloc("This text can be translated as well!") `.

So when you create a label in a dialog, you should always write the text as

```lua
dialog:create_label(1, pyloc "Label Caption in my primary language")
```

### What happens next?

Whenever PYTHA executes your plugin, it collects all `pyloc` strings from your source code and creates a translation base file named `plugin-name.base.xlf`. The file is a translation file in the widely used XLIFF translation format.

If you want to add a new language for your plugin (e.g. Chinese), copy the base file (we suggest that you name the copy according to the target language, e.g. `*plugin-name.cz.xlf`). And then add translations to the new translation file. Every professional tranlator should  know how to handle xliff-files, but if you have to do it yourself, we suggest, you use a tool like Poedit (open source, install offline) or Weblate (free plan available, cloud-based) for the task. *Note that there are many similar tools and this is not a formal endorsement of any particular one, but just a suggestion based on our own experience.*

## See also