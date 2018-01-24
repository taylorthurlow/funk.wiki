### Simplicity
`funk` is designed to have a minimal number of basic constructs. Assuming some basic experience with functional languages, it will be simple to learn, and the feature set as minimal as possible, while still providing adequate tools to process data in a number of formats.

### Orthogonality
Because the language is dynamically typed, `funk` needs to do some background processing in order to be memory-efficient. Programmers can write code without worrying about types, and the interpreter will determine the data type that best fits the data, without wasting memory. If an input dataset consisting of integers only requires 4 bits per integer, the interpreter will adjust memory allocation to fit the data. The number of exceptions is low - interoperability between types is definitely a focus of design.

### Level of Abstraction
The dynamic type system along with our syntactic design decisions means that the level of abstraction is medium/high.

### Expressivity
Expressivity is low. `funk` is designed to process different types of datasets, and there is generally one good way to solve a given problem.

### Cost
One of many goals in the design of `funk` is to minimize breaking changes between releases. This, coupled with the fact that the language is purpose-built and as simple as possible, means that cost is low. Learning time is low, developer time requirement is low, and assuming that a data set stays the same, funk code will continue working. Parallel processing means that performance is high, and our dynamic type system ensures that memory cost is low as possible.

### Portability
`funk` is designed to be portable between UNIX-based operating systems. Installation only involves installing the `funk` interpreter. This is required to run any code, and there will be no support for packaged binaries.