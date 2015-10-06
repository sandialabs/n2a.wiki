# Operators #

| Associativity | Precedence | Operator | Description |
|:--------------|:-----------|:---------|:------------|
| Left to Right | 1          | .        | Namespace delimiter |
|               |            | func()   | Function call |
|               |            | `[]`     | Matrix constants |
|               |            | ()       | Override precedence |
|               |            | '        | Derivative w.r.t. time |
| Right to Left | 2          | -        | Unary minus (makes a negative number) |
|               |            | !        | Logical NOT; Matrix inversion |
|               |            | ~        | Matrix transpose |
|               | 3          | ^        | Exponentiation |
| Left to Right | 4          | `*`      | Multiply    |
|               |            | &        | Matrix elementwise multiply |
|               |            | /        | Divide      |
|               |            | %        | Modulo      |
|               | 5          | +        | Add         |
|               |            | -        | Subtract    |
|               | 6          | <        | Less than   |
|               |            | <=       | Less than or equal to |
|               |            | >        | Greater than |
|               |            | >=       | Greater than or equal to |
|               | 7          | ==       | Equal to    |
|               |            | !=       | Not equal to |
|               | 8          | &&       | Logical AND |
|               | 9          | `|``|`   | Logical OR  |
|               | 10         | ,        | Separate expressions in a list, or elements in a row of a matrix. |
|               | 11         | ;        | Separate rows in a matrix |
| None          | 12         | =        | Defines a state variable |
|               |            | =:       | Defines a temporary value |
|               |            | =+       | Defines a state variable that accumulates the sum across multiple parts. Warning! This does _not_ have the same semantics as += in C++. |
|               |            | =*       | Defines a state variable that accumulates the product across multiple parts |
|               |            | =<       | Defines a state variable that selects the minimum across multiple parts |
|               |            | =>       | Defines a state variable that selects the maximum across multiple parts |
|               | 13         | @        | Separate assignment expression from conditional expression. |