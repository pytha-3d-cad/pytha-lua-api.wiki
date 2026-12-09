These pages contain a documentation of the PYTHA-Lua api for developers intent on creating plugins for PYTHA.

## Recommended VS Code extension

For autocomplete, inline parameter documentation, snippets and a `config.xml` schema, install **[PYTHA Lua Support](https://marketplace.visualstudio.com/items?itemName=pytha-3d-cad.pytha-lua-support)** from the Visual Studio Code Marketplace. Every API entry in this wiki has a corresponding stub with `@param` / `@return` annotations and a direct link back here.

```
ext install pytha-3d-cad.pytha-lua-support
```

The same extension also contains the debugger for PYTHA plugins — see [[Debugging with VS Code|Debugging-with-VS-Code]].

## Getting started

A basic understanding of the programming language **Lua** is required. Many resources on Lua can be found on the web, but the guide "[Programming in Lua](https://www.lua.org/pil/contents.html)" is a very good starting point (note that this is the online version of a [book](https://www.lua.org/pil/) and the most recent editions are only available in print). For hardcore-programmers, we recommend the [Lua reference manual](https://www.lua.org/manual/5.3/).

If you want to create your first PYTHA-Plugin, we recommend that you start from one of the provided samples. Take a look at the tutorial [[My first PYTHA-Plugin|1. My first PYTHA-Plugin]] to get some ideas.

The PYTHA Lua API is split into different namespaces which have their own documentation:

- [pytha](pytha) for PYTHA modelling functionality
- [pyui](pyui) for creating user interfaces like dialog boxes
- [pyio](pyio) for file IO and persisting settings
- [pyux](pyux) for user interactions with the scene
- [pyview](pyview) for the view, cameras, layers and display of the graphics
- [pyplot](pyplot) for creating and managing plot sheets, details, sections and annotations
- [pydim](pydim) for creating dimensions in the model
- [pymsg](pymsg) for cooperation between plugins via message handlers
- [pygeo](pygeo) for 2D geometry processing helpers (polygon cleanup, offsetting)
- [pymath](pymath) for tensor and matrix math (multiplication, transposition) and quaternions

### Notes
- PYTHA uses **Lua Version 5.3**.
- The PYTHA Lua runtime is a customized version with extensions to the Lua syntax and some restrictions regarding the standard libraries. See [Lua Runtime](Lua-Runtime)
- Plugins can be debugged in Visual Studio Code with breakpoints, variable inspection and stepping. See [[Debugging with VS Code|Debugging-with-VS-Code]]

### Disclaimer
The PYTHA Lua API is under continuous development. Functions, parameters, return values and behaviour may be changed, extended or removed in future versions of PYTHA without prior notice. Functions that are not described in this documentation are not part of the supported API and must not be relied upon.

This documentation is provided "as is" and for information purposes only. It has been prepared with care, but PYTHA Lab GmbH makes no warranties, express or implied, as to its accuracy, completeness or fitness for a particular purpose. To the extent permitted by law, PYTHA Lab GmbH accepts no liability for damages arising from the use of this documentation or of plugins built with the API. Plugin authors are responsible for testing their plugins with each PYTHA version they support.
