## Storage
### Memory Allocation
> Statically or dynamically allocated?
> I'm thinking dynamically due to the fact that we have dynamic typing and because data sets handled may grow. However, speed sacrifice. What do you guys think? - Jordan

## Scoping
### Flexibility
> Is scope dynamic or static?
> I'm thinking static unless you guys can think of a good reason for having dynamic scoping.
### Blocks
> How is a block defined? Semantics of blocks (if any)?
> Pretty sure we decided on using braces (`{}`). Not sure if there is anything to say about semantics. - Jordan
### Nesting
> Discuss nesting rules. 
### Variables
> Semantics of constants and globals.
> Since we are using a functional language and variables are immutable, technically all variables are constants right? - Jordan
### Declaration
> Must a variable declaration precede usage?

## Type System
### Primitives
> List primitives and structures.
- `int`: 32-bit two's complement integer?
- `short`: 16-bit two's complement integer?
- `long`: 64-bit two's complement integer?
- `float`: 32-bit IEEE 754 floating point number?
- `double`: 64-bit IEEE 754 floating point number?
- `bool`: True/False or 1/0? Type promotion to int?
- `char`: 16-bit unicode?
### Enumeration Types
> Do we want this? How is it implemented?
### Arrays
> Do we want this? Static or dynamic?
### Type

Funk is dynamically typed. This is done to keep front-load memory costs down, something especially important for a language intended for data processing. The dynamic type system helps to lower memory costs by using data types efficiently.
Funk's type system is dynamic therefore types do not need to be explicitly declared. But Funk benefits from advantages of static type systems as it allows the programmer to explicitly assign values to a certain type. A type safe expression includes assigning a value to a variable. But the programmer may specify the type of a variable at any point, this can increase the performance as well as robustness of these systems.  

> Add another type to discuss.
### Pointer and Reference Variables
> Do we want this?
### Checking and Safety
> How do we check safety? Duck typing?
### Garbage Collection
> Built in? Manual?
> I'm thinking built in unless interaction with hardware is important to language? - Jordan
> 
>I think built in would be best since we're an interpreted language - Phillip