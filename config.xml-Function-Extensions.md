A Function extension supplies a button in the PYTHA user interface. The user can invoke the function by pressing that button.

Declaration of a function extension in the `config.xml`:

```xml
<extension type="function">
    <entry-point>main</entry-point>
    <caption>Text of the Button</caption>
    <description>A short description of the function goes here.</description>
    <help-file>help.html</help-file>
</extension>
```