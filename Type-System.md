Funk is dynamically typed. This is done to keep front-load memory costs down, something especially important for a language intended for data processing. The dynamic type system helps to lower memory costs by using data types efficiently.

Funk's type system is dynamic therefore types do not need to be explicitly declared. But Funk benefits from advantages of static type systems as it allows the programmer to explicitly assign values to a certain type. A type safe expression includes assigning a value to a variable. But the programmer may specify the type of a variable at any point, this can increase the performance as well as robustness of these systems.  

### Primitives
- `int8`: 8-bit signed integer
- `int16`: 16-bit signed integer
- `int32`: 32-bit signed integer
- `int64`: 64-bit signed integer
- `uint8`: 8-bit unsigned integer
- `uint16`: 16-bit unsigned integer
- `uint32`: 32-bit unsigned integer
- `uint64`: 64-bit unsigned integer
- `float16`: 16-bit IEEE 754 floating point number
- `float32`: 32-bit IEEE 754 floating point number
- `float64`: 64-bit IEEE 754 floating point number
- `bool`: True/False represented as a 1-byte integer
- `char`: 16-bit Unicode character

### Strings
`string`s are not primitives. They are implemented as an array of `char`s. They cannot be coerced into integers.

### Enumeration Types
`enum`s are included in Funk. They are implemented using integers, and can be coerced into integers.

### Arrays
Arrays are included in Funk. Due to it's functional nature, arrays are implemented statically. All array functions typical of an interpreted language are present: size/length, slicing, sub-arrays, as well as reverse.

#### Associative Arrays
Associative arrays, called `hash`es in Funk, are supported.

#### Lists
Funk includes lists. They are implemented as linked lists.

### Data Structuring
While Funk does not support full-blown classes, it does implement `struct`s and `tuple`s. 

### Pointer and Reference Variables
Neither pointer variables nor reference variables are featured in Funk as they are not relevant to the problem domain.

### Checking and Safety
Type checking is performed dynamically, because Funk is dynamically typed. The goal of Funk's type checking system is to be as liberal as possible with type interoperability and type coercion, without loss of information. In any instance where implicit type conversion will cause a loss of information, Funk will stop execution and throw an error. There will be a means provided to explicitly convert between types which will ignore any loss of information.

### Garbage Collection
Garbage Collection will be a built-in feature of Funk that will automatically reclaim memory for reuse.
