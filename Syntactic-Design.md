## Variables
### Immutability
Since Funk is a purely functional language, any type variable is immutable (think of `const` in C++).

### L-Value Access (Memory/Address Access)
Funk has no design space for any kind of reference/pointer system, since having access to memory that is outside of the function would cause that function to no longer be pure.
Access to memory only inside of the function wouldn't serve enough of a purpose to warrant implementation, especially since variables are immutable by nature.

## Functions
### Scoping
As a purely functional language, each function exists in its own scope, one that is outside of the global scope. 
Since functions aren't allowed to access or modify any outside values, there is no need for them to have such values in scope.

## Type System
Funk is dynamically typed. This is done to keep front-load memory costs down, something especially important for a language intended for data processing.
The dynamic type system helps to lower memory costs by using data types efficiently.

## Reserved Words

### Conditional
- `if`, `else if`, `then`
- `for`
- `while`

> Is `then` necessary since we are going to utilize `{ }`? - Jordan

### General

#### Primitive Types
- `int`, `short`, `long`
- `float`, `double`
- `char`
- `bool`

### Data Processing
- `table`

Type for holding datasets

> How will `table` work? Like a matrix/multi-dimensional array? We should probably include descriptions for unfamiliar data types. - Jordan

## Operators

### Arithmetic
- `=`
- `+`, `+=`
- `-`, `-=`
- `*`, `*=`
- `/`, `/=`
- `%`, `%=`
- `^`, `^=`

> Are you guys okay with utilizing an exponent feature? - Jordan

### Comparators
- `==`, `!=`
- `>`, `>=`
- `<`, `<=`
- `||`, `&&`

### Miscellaneous
- `{}`
- `()`
- `[]`
- `;`