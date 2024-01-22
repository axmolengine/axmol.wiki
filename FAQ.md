# Frequently Asked Questions

**Q. What kind of memory management uses Axmol?**

A. Axmol uses Reference Counting for historical reasons. In this Wiki, there is a comprehensive [Memory Management Tutorial](https://github.com/axmolengine/axmol/wiki/Memory-Management) available for reference. As of now, there are no current plans to adopt smart pointers, but we are open to proposals.

***

**Q. Axmol is a C++ engine, so why there is a Lua option?**

A. [You can choose between C++ and Lua during the installation](https://github.com/axmolengine/axmol/blob/dev/docs/DevSetup.md). The reason for choosing Lua is because it's a faster way of prototyping and testing ideas, as there are no compilation times. It's as easy as closing and reopening the application. If you want to work simultaneously with Lua and C++ in the same project, you'll need to use **toLua** (more instructions [here](https://github.com/axmolengine/axmol/blob/dev/tools/tolua/README.md)). 

***

**Q. What does the engine name `Axmol` stands for?**

A. The Axmol word structure:
    - `a`: one
    - `x`: unknown, or comes from Cocos2d-x
    - `mol`: molecule
- The Axmol pronunciation: `/æksmoʊl/`
- The Axmol slug:
    - Axmol is a fork of Cocos2d-x v4.0
    - Axmol is an engine with various low level capabilities, like molecules in our real world.
    - Axmol is a multi-platform engine for desktop, Xbox (UWP) and mobile games.

***

**Q. How can I contribute with the project or make a donation?**

A. Please check our [How to Contribute page](https://github.com/axmolengine/axmol/wiki/How-to-contribute-%E2%80%90-Donate).

