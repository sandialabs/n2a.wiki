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
| None          | 12         | =        | Declares a state variable and defines how to compute it. Note that all "=" operators declare the existence of their left-hand side as well as specify the equation(s) that compute its value. |
|               |            | =:       | Declares a temporary value. Unlike state variables, this value is immediately available in other calculations at the current time step, provided no circular dependency is created. Value is not stored beyond current cycle. |
|               |            | =+       | Declares a state variable which accumulates the sum of calculations from multiple instances. In terms of the Map-Reduce paradigm, this is a reduce operation. A typical use might be synapses that add to the current of their containing neuron. The sum is finalized at the end of the current cycle. |
|               |            | =*       | Reduce product |
|               |            | =<       | Reduce minimum |
|               |            | =>       | Reduce maximum |
|               | 13         | @        | Separate assignment expression from conditional expression. |