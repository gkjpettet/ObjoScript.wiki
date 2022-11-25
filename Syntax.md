ObjoScript is designed to be easy to pickup (it is being used in a game-making app for newcomers to programming) and expressive. It is heavily inspired by [Wren]. It's C-like (in that it is a curly braces language) but does not require semicolons after each statement.

Currently ObjoScript compiles scripts directly from source code into bytecode. It does not compile ahead of time. This _may_ change in the future to allow distribution of precompiled ObjoScript code.

## Comments
These begin with `\\` and run to the end of the line:

```wren
// This is a comment.
var a = 10 // They can end a line.
var list = [1, 
2, // They can be within a list or map literal.
3
]
```

## Reserved words
ObjoScript contains several keywords which cannot be used as identifiers in your code. Like the rest of ObjScript they are **case-sensitive**:

```wren
and, as, asset, breakpoint, class, continue, constructor, else, exit, export, 
false, for, foreach, foreign, function, if, import, in, is, not, nothing, or, 
return, static, super, then, this, true, var, while, xor
```

[Wren]: https://wren.io