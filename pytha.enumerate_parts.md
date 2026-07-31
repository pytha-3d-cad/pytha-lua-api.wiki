Especially for [part selector](config.xml-Part-Selector) extensions, it is necessary to enumerate all parts:

```lua
pytha.enumerate_parts()
```

This function should be used in a lua `for ... in ... do` loop as follows:

```lua
for part in pytha.enumerate_parts() do
    ... -- do something with part
end
```

where `part` is an [`element handle`](pytha-Element-Handles).