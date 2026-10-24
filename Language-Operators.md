| Associativity | Precedence | Operator     | Description |
|:--------------|:-----------|:-------------|:------------|
| Left to Right | 1          | .            | Namespace delimiter |
|               |            | function()   | Function call |
|               |            | variable()   | Access matrix element |
|               |            | \[\]         | Matrix constant |
|               |            | (expression) | Override precedence |
|               |            | '            | Derivative with respect to time |
| Right to Left | 2          | ^            | Exponentiation |
|               | 3          | -            | Unary minus (makes a negative number) |
|               |            | !            | Logical NOT; Matrix inversion. !A\*A will be as close as possible to the identity matrix, regardless of the shape of A. |
|               |            | ~            | Matrix transpose |
| Left to Right | 4          | \*           | Multiply. For matrices, this is the usual whole-matrix multiply. |
|               |            | &            | Matrix elementwise (Hadamard) multiply |
|               |            | /            | Divide      |
|               |            | %            | Modulo. Result has same sign as divisor. |
|               | 5          | +            | Add         |
|               |            | -            | Subtract    |
|               | 6          | <            | Less than   |
|               |            | <=           | Less than or equal to |
|               |            | >            | Greater than |
|               |            | >=           | Greater than or equal to |
|               | 7          | ==           | Equal to. For A==B where both A and B are matrices, this returns a scalar indicating that A and B have the same shape and every corresponding element is equal. If only one of A or B is a matrix, this returns a matrix of booleans (0 or 1) comparing each element to the scalar. |
|               |            | ==&          | Equal to. For A==B where both A and B are matrices, returns a matrix of booleans indicating the result of elementwise comparison. The `&` suffix exists specifically to disambiguate elementwise versus whole-matrix comparison. |
|               |            | !=           | Not equal to. If both operands are matrices, returns a boolean scalar. |
|               |            | !=&          | Not equal to. If both operands are matrices, returns a boolean matrix. |
|               | 8          | &&           | Logical AND |
|               | 9          | \|\|         | Logical OR  |
|               | 10         | ,            | Separate expressions in a list, or elements in a row of a matrix. |
|               | 11         | ;            | Separate rows in a matrix |
| None          | 12         | =            | Defines a variable. By default it is temporary unless the compiler determines that it must be state (saved and buffered). |
|               |            | =:           | Defines a variable and explicitly makes it state rather than temporary. |
|               |            | =;           | Defines a variable and hints that it should be temporary, even if some criteria are not met (see [Language: Order of Evaluation](wiki/Language#order-of-evaluation)). The compiler will respect this if possible, but may still need to make it a state variable. |
|               |            | =+           | Defines a state variable that accumulates the sum across multiple parts. This is a type of reduction operator. There is no corresponding =- operator because it would be ambiguous with an equation that starts with negation. |
|               |            | =*           | Accumulates the product |
|               |            | =/           | Accumulates the quotient (product of reciprocals) |
|               |            | =<           | Accumulates the minimum |
|               |            | =>           | Accumulates the maximum |
|               | 13         | @            | Indicates conditional execution of an expression. |