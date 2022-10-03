| Associativity | Precedence | Operator | Description |
|:--------------|:-----------|:---------|:------------|
| Left to Right | 1          | .        | Namespace delimiter |
|               |            | func()   | Function call |
|               |            | \[\]     | Matrix constants |
|               |            | ()       | Override precedence; Access matrix elements |
|               |            | '        | Derivative w.r.t. time |
| Right to Left | 2          | ^        | Exponentiation |
|               | 3          | -        | Unary minus (makes a negative number) |
|               |            | !        | Logical NOT; Matrix inversion |
|               |            | ~        | Matrix transpose |
| Left to Right | 4          | \*       | Multiply; Whole-matrix multiply |
|               |            | &        | Matrix elementwise multiply |
|               |            | /        | Divide      |
|               |            | %        | Modulo. Result has same sign as divisor. |
|               | 5          | +        | Add         |
|               |            | -        | Subtract    |
|               | 6          | <        | Less than   |
|               |            | <=       | Less than or equal to |
|               |            | >        | Greater than |
|               |            | >=       | Greater than or equal to |
|               | 7          | ==       | Equal to; Whole-matrix comparison (structure and elements must all match) |
|               |            | !=       | Not equal to; Whole-matrix comparison |
|               | 8          | &&       | Logical AND |
|               | 9          | \|\|     | Logical OR  |
|               | 10         | ,        | Separate expressions in a list, or elements in a row of a matrix. |
|               | 11         | ;        | Separate rows in a matrix |
| None          | 12         | =        | Defines a variable. By default it is temporary unless the compiler determines that it should be state. |
|               |            | =:       | Defines a state variable |
|               |            | =+       | Defines a state variable that accumulates the sum across multiple parts. Warning: this does _not_ have the same semantics as += in C++. |
|               |            | =*       | Accumulates the product |
|               |            | =/       | Accumulates the quotient (product of reciprocals) |
|               |            | =<       | Accumulates the minimum |
|               |            | =>       | Accumulates the maximum |
|               | 13         | @        | Indicates conditional execution of an expression. |