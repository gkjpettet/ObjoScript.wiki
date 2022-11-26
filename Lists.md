A list is a single-dimensional collection of objects where each element in the list can be referenced with an integer index. These are equivalent to arrays in Xojo. Elements can be of any type, including other lists. Lists are instances of the `List` class.

Here is a list containing three elements of various types:

```objo
[10, "monkey", true]
```

## Accessing elements
Accessing an element in a list is done by calling the `subscript operator` on the list with the (0-based) index of the element you want:

```objo
var heroes = ["Iron Man", "Hulk", "Black Panther"]
System.print(heroes[0]) // Iron Man
System.print(heroes[2]) // Black Panther
```

Negative indices count backwards from the end:

```objo
System.print(heroes[-1]) // Black Panther
System.print(heroes[-2]) // Hulk
```

It's a runtime error to pass an index that is out of bounds. You can find the bounds using `count`:

```objo
System.print(heroes.count) // 3
```
