## Storage

### Memory Allocation
Because Funk's goal is to make processing large volumes of data easier for programmers, memory is dynamically allocated. Funk programmers will not have to worry about tedious tasks such as manual type conversion or duplicating tables just to add a single row.

## Scoping

### Flexibility
Funk is statically scoped. We wanted to emphasize readability of code here, and for our purposes had no real need for dynamic scoping, especially considering the plethora of drawbacks tied to adopting it.

### Blocks
We use C-style curly braces to define blocks. While viable alternatives exist, we chose to use the curly brace to define blocks to keep code looking concise while still visibly representing blocks.

### Nesting
> Discuss nesting rules. 

### Variables
A true functional language, Funk features only immutable variables, thus all variables are automatically constant. This design choice was made to encourage thread-safety, an important quality in functional programming.
> Also discuss globals.
> Do you guys agree with the above?  

### Declaration
> Must a variable declaration precede usage?
> If it's dynamically typed, yes. --taylor

## Type System

