This repository contains the following:

1. The reference implementation of the ObjoScript compiler and virtual machine (VM) as a Xojo module.
2. A comprehensive test suite.
3. An interactive code editor and debugger.

## Structure of the repo
- **core library** (contains the core ObjoScript libary)
- **plugins** (contains plugins required for the dev harness only)
- **resources** (images, code editor theme, etc)
- **src** (the Xojo project as source code)
- **tests** (ObjoScripts and text files - part of the test suite)

### core library
This folder contains a single file - `core.objo`. This file must be loaded by the VM before any other code. You can see how it's used by inspecting the code in `ObjoScript.Compiler.TokeniseCore()`

### plugins
Whilst ObjoScript itself does not require any external code / plugins to work, the dev harness (which showcases ObjoScript's features) does use a few plugins. If you don't already have them, you'll need to copy them into Xojo's _Plugins_ folder and restart Xojo. These are described below:

#### `#CoreClasses` and `TreeView`
These are demo versions of [Einhugur's excellent TreeView control][Einhugur]. I use them in the dev harness to display the AST, call frame information in the debugger and the bytecode disassembly. If you compile the dev harness for production the plugin will present a message box saying that the app is compiled with a demo version of the plugin.

#### `TextInputCanvas`
This is an open source plugin, again maintained by Einhugur software that serves as the basis for the code editor included in the repo. If you would like to use the code editor in non-ObjoScript projects, please consider purchasing it from [XUI Software].

#### resources
This folder contains resources required by the demo app. It's mostly images but with some additional items like the theme for the code editor.

#### src
The source code can be found within this folder. The `dev harness` folder inside contains the Xojo project for the main desktop demo app. This has both the ObjoScript IDE as well as the test suite. It compiles and runs on macOS, Windows and Linux.

#### tests
There are two folders inside: `expected` and `source`. The `expected` folder contains `.txt` files with the expected results from running the scripts inside the `source` folder. Their contents is used by the test suite.

[Einhugur]: https://einhugur.com/Html/TreeView/index.html
[XUI Software]: https://xui.software