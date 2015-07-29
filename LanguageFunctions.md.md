# Functions #

## Pseudo-Functions ##

| Name | Description |
| ---- | ---- |
| prefix=$connect(name,...) | Declares that "prefix" is an instance of a connected part. The list of part names is a hint about what this connection can handle. All descendants of a part are also implicitly allowed. However, a connection may be used against any part that has the right variable names, even it is not listed here. |
| $event(expression,delay,trigger) | Indicates that "expression" satisfied the given "trigger" at a point "delay" seconds in the past. This function has two effects. It wakes the instance in which it appears, and returns true (nonzero) for the first cycle following the delivery of the event.<br><br>expression -- Typically a variable from a connected instance, which we wish to monitor for some change. May also be a more complex expression. For example, it may compare a variable to a certain threshold value.<br><br>delay -- Number of seconds from when the expression triggers the event until it wakes this part. Simulators should make best effort to wake the part at the right time, but the actual delivery of the event could be earlier or later than the requested delay. For example, a fixed-step simulator may quantize the delay to the nearest time step. Default value is 0, which means no simulation time should pass. Even if this instance evaluates in the cycle where the event is triggered, a time value of 0 causes it to be re-queued and evaluated in another cycle 0 seconds later.<br><br>trigger -- A string which indicates which kind of change to monitor for. "rise" means trigger an event when the value of expression changes from zero to nonzero. "change" means any change in value. Default is "rise". |
| prefix=$include(name) | Appends named equation set, while boxing them in the prefix. |
| parent=$inherit(name) | Appends named equation set directly. Variable on LHS is ignored, but must be unique within the containing equation set. |

## Predefined Functions ##

All backends are expected to support these functions, though in practice some may not. If a backend does support a function listed here, then it must follow the given semantics exactly. Any function not listed here has arbitrary semantics defined by the backend, and is less likely to be portable.

Most "three letter" functions have the same meaning as typically defined by the C standard library. The semantics of real-valued functions (that is, R->R) are extended to act as a visitor on the elements of matrix. Thus, exp(**A**) is the same as exp(_a_) for all elements _a_ of **A**, and the return value is another matrix with the processed elements.

All angles are in radians.

| Name | Description |
| ---- | ---- |
| abs(a) | Absolute value of a. |
| cos(angle) | Cosine of angle. |
| exp(a) | Raise the base of the natural logarithm to the power a, that is, e`^`a. |
| gaussian(dimension) | Returns a random draw from a Gaussian distribution with mean 0 and variance 1. See uniform().<br>dimension – Number of elements in resulting vector. If 1, then returns a scalar. If 2 or greater, then returns a vector. Default is 1. |
| grid(i,nx,ny,nz) | Returns a point in space as a 3-vector. Output is scaled to fit in a unit cube.<br>i -- the index of the current element.<br>nx,ny,nz -- the number of elements along each dimension. Default is 1.<br><br>This function assumes you are tessellating a region of space by equal-sized blocks, and that each element is at the center of its block. Thus, grid($index,10) would produce x coordinates: 0.05,0.15,0.25...,0.95. (Without additional parameters, the y and z coordinate would both be 0.5.) You may multiply the output of grid() by a matrix or add an offset vector to obtain other patterns.<br><br>If you wish to achieve a different ordering of the dimension (for example z-major) then multiply by a permutation matrix. |
| matrix("filename",row,column) | Retrieves a matrix element from the named file. The elements are mapped to a unit square, such that row and column are both in [0,1]. The return value is interpolated between the nearest neighbors. Any access outside of [0,1] returns the nearest interpolated value along the edge of the matrix.<br><br>Several different matrix file formats are automatically recognized. In general, the backend will cache the matrix to minimize access time. |
| matrixRaw("filename",row,column) | Retrieves a matrix element from the named file. Row and column are converted to integers. Any access outside of [0,rows-1] and [0,columns-1] returns the nearest value along the edge of the matrix. See matrix(). |
| norm(n,A) | The n-norm of the matrix A as if it were unwound to a vector.<br>0 -- Counts the number of nonzero elements.<br>1 -- "Manhattan distance"<br>2 -- "Euclidean distance"<br>INFINITY -- Finds the maximum of the absolute values.<br>Any other positive n -- (sum abs(a)<sup>n</sup>)<sup>1/n</sup> |
| pulse(x,width,period,rise,fall) | Generate square and triangular waves. Returns values in [0,1]. Exact shape of wave depends on input parameters.<br>x – Independent variable. In practice this is time or some function thereof. First rise starts at 0. Any negative value results in an output of 0.<br>width – Time from end of rise to start of fall. That is, how long the output remains at 1.<br>period – Amount of time between start of rise in one cycle and start of rise in next cycle. If 0, does not repeat. Default is 0.<br>rise – How long for output to change from 0 to 1. Default is 0 (instantaneous).<br>fall – How long for output to change from 1 to 0. Default is 0 (instantaneous). |
| sin(angle) | Sine of angle. |
| tan(angle) | Tangent of angle. |
| trace(expression,"column name") | Sends the value of expression to a table on standard-out. The result of this function is the value of the expression itself, so this may be used to wrap any part of a larger expression. If “column name” is omitted, the associated column in the table gets an automatically-generated unique name based on part prefixes and indices. A column name is only generated the first time trace() is called for a given instance. Even if "column name" is a dynamic expression, any changes in its value will be ignored after that. If two trace() calls use the same column name, they may or may not be folded into a single column, depending on the backend. |
| uniform(dimension) | Returns a random number in [0,1] with uniform distribution. See gaussian(). <br>dimension – Number of elements in resulting vector. If 1, then returns a scalar. If 2 or greater, then returns a vector. Default is 1. |