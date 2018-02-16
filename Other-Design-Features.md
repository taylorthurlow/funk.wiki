## Storage

### Memory Allocation
> Statically or dynamically allocated?
> I'm thinking dynamically due to the fact that we have dynamic typing and because data sets handled may grow. However, speed sacrifice. What do you guys think? - Jordan
> I think speed sacrifice is OK for the flexibility of being able to change sizes, especially since users will be working w/ so many data structures all the time

## Scoping

### Flexibility
Funk is statically scoped. We wanted to emphasize readability of code here, and for our purposes had no real need for dynamic scoping, especially considering the plethora of drawbacks tied to adopting it.

### Blocks
We use C-style curly braces to define blocks. While viable alternatives exist, we chose to use the curly brace to define blocks to keep code looking concise while still visibly representing blocks.

### Nesting
> Discuss nesting rules. 

### Variables
> Semantics of constants and globals.
> Since we are using a functional language and variables are immutable, technically all variables are constants right? - Jordan

### Declaration
> Must a variable declaration precede usage?
> If it's dynamically typed, yes. --taylor

## Type System

### Primitives
Primitives and Structures:
- `int`: 32-bit two's complement integer?
- `short`: 16-bit two's complement integer?
- `long`: 64-bit two's complement integer?
- `float`: 32-bit IEEE 754 floating point number?
- `double`: 64-bit IEEE 754 floating point number?
- `bool`: True/False or 1/0? Type promotion to int?
- `char`: 16-bit unicode?

> Opinions on doing `int4`, `int8`, through `int64`? Personally I find the words short/long/double annoyingly complicated. --taylor

### Enumeration Types
> Do we want this? How is it implemented?
> I can't think of a reason not to implement it. --taylor

### Arrays
> Do we want this? Static or dynamic?

### Type
Funk is dynamically typed. This is done to keep front-load memory costs down, something especially important for a language intended for data processing. The dynamic type system helps to lower memory costs by using data types efficiently.

Funk's type system is dynamic therefore types do not need to be explicitly declared. But Funk benefits from advantages of static type systems as it allows the programmer to explicitly assign values to a certain type. A type safe expression includes assigning a value to a variable. But the programmer may specify the type of a variable at any point, this can increase the performance as well as robustness of these systems.  

> Add another type to discuss.

### Pointer and Reference Variables
> Do we want this?
> No from me, don't think it fits the focus of what our users want to do - Ian
> Agreed, no point. --taylor

### Checking and Safety
> How do we check safety? Duck typing?

### Garbage Collection
Garbage Collection will be a built-in feature of Funk that will automatically reclaim memory for reuse. This will allow the programmer to create new objects without worrying about memory management. 
