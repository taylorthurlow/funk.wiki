## Variables

### Scoping
Funk is statically scoped. We wanted to emphasize readability of code here, and for our purposes had no real need for dynamic scoping, especially considering the plethora of drawbacks tied to adopting it.

Global variables are supported.

Variable definition must precede usage of the variable due to Funk's dynamically typed nature.

#### Blocks
We use C-style curly braces to define blocks. While viable alternatives exist, we chose to use the curly brace to define blocks to keep code looking concise while still visibly representing blocks.

### Immutability
Since Funk is a purely functional language, any type variable is immutable (think of `const` in C++).

### L-Value Access (Memory/Address Access)
Funk has no design space for any kind of reference/pointer system, since having access to memory that is outside of the function would cause that function to no longer be pure.
Access to memory only inside of the function wouldn't serve enough of a purpose to warrant implementation, especially since variables are immutable by nature.

### Initialization
Funk allows for the definition of variables without the need to indicate a data type. However, because variables are immutable, they must be initialized immediately.

## Functions
### Scoping
As a purely functional language, each function exists in its own scope, one that is outside of the global scope. 
Since functions aren't allowed to access or modify any outside values, there is no need for them to have such values in scope.

Nested functions, due to their usefulness in functional languages (for example, programming loops) means that nested functions are supported.

### Definition
Because Funk uses dynamic typing, function definition is fairly simple. Instead of being identified by a return type, they are identified by the keyword `func`. Furthermore, parameter types do not need to be specified. Example: `func add(x, y)`

### Calling
A Funk function is called simply by its name and parameters. For example, a function defined 

`func add(x, y) { return x + y }` 

would be called using 

`add(a, b)`

and acted upon as the data type it returns.

## Type System
Funk is dynamically typed. This is done to keep front-load memory costs down, something especially important for a language intended for data processing. The dynamic type system helps to lower memory costs by using data types efficiently.

## Case Sensitivity
Funk is a case insensitive language in all respects, from reserved words to variables. 

That is to say, `IF` is equivalent to the reserved word `if`. 

`x = 1; X = x` would throw an error since `X` was already defined.

## Reserved Words

### Conditional
- `if`, `else if`
- `switch`, `break`

### Looping
- `for`
- `while`


### General

#### Primitive Types
- `int`, `short`, `long`
- `float`, `double`
- `char`
- `bool`

### Data Processing
- `table` : Type for holding data sets

> A table functions as a multi-dimensional array and is declared by the format table foo = ({row},{col}) where row and column are ....

## Operators

### Arithmetic
- `=`       : Assignment 
- `+`, `+=` : Addition / Addition Assignment
- `-`, `-=` : Subtraction / Subtraction Assignment
- `*`, `*=` : Multiplication / Multiplication Assignment
- `/`, `/=` : Division / Division Assignment
- `%`, `%=` : Modulo / Modulo Assignment
- `^`, `^=` : Exponent / Exponent Assignment
- `()`      : Grouping

> Are you guys okay with utilizing an exponent feature? - Jordan

### Comparators
- `==`      : Equal
- `!=`      : Not Equal
- `>`, `>=` : Greater Then / Greater then Or Equal to
- `<`, `<=` : Less Then / Less then Or Equal to
- `&&`      : Logical And
- `||`      : Logical Or
- `!`       : Logical Not

### Scope
- `{}` : Function and Conditional Scope Identifier
- `;`  : New inline expression indicator

### Parameter Notation
- `()` : Parameter Space

### Indexing
- `[]` : Notation for data indices