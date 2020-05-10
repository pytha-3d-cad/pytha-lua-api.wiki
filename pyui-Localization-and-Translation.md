The PYTHA software is available in many languages and the Lua Api makes it easy for you to translate your plugins as well.

### First Steps for Translation

If you are a developer, the most important take-away is the following: All strings that will appear in the user interface (i.e. all strings that might be translated) should be written as

```lua
pyloc "This text can be translated"
```

or

```lua
pyloc("This text can be translated")
```


## See also