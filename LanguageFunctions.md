## Pseudo-Functions ##

### prefix=$connect(name,...) ###
Declares that "prefix" is an instance of a connected part. The list of part names is a hint about what this connection can handle. All descendants of a named part are also implicitly allowed. Note however that a connection may be made to any part that has the right variables, even if it is not listed.

### $event(expression,delay,trigger) ###
Indicates that "expression" satisfied the given "trigger" at a point "delay" seconds in the past. This function has two effects. It wakes the instance in which it appears, and returns 1 during the first cycle following the delivery of the event. Returns 0 in all subsequent cycles, until another event is received.

* expression -- Typically a variable from a connected part, which we wish to monitor for some change. May also be a more complex expression. For example, it may compare a variable to a certain threshold value.

* delay -- Number of seconds from when the expression triggers the event until it wakes this instance. Simulators should make best effort to wake the instance at the exact time, but the actual delivery of the event could be earlier or later than the requested delay. For example, a fixed-step simulator may quantize the delay to the nearest time step. Also note that in larger (cluster) computers, events may arrive out of order or even get lost in transit. Handling of anachronistic events is simulator specific.  
Default if delay is unspecified is to process the event in the next regularly scheduled cycle for this part (no-care). You can also specify no-care with any negative number.  
A delay value of 0 means no simulation time should pass. A new event will be created and delivered in the next available cycle. Ideally, the simulator will insert a cycle 0 seconds after the current one.

* trigger -- A string which indicates which kind of change to monitor for. "rise" means trigger an event when the value of expression changes from 0 to nonzero. "fall" means trigger when the value goes from nonzero to 0. "change" means any difference in value. Default is "rise".

## Predefined Functions ##

All backends are expected to support these functions, though in practice some may not. If a backend does support a function listed here, then it must follow the given semantics exactly. Any function not listed here has arbitrary semantics defined by the backend, and is less likely to be portable.

Most "three letter" functions have the same meaning as typically defined by the C standard library. The semantics of real-valued functions (that is, R->R) are extended to act as a visitor on the elements of matrix. Thus, exp(**A**) is the same as exp(_a_) for all elements _a_ of **A**, and the return value is another matrix with the processed elements.

All angles are in radians.

### abs(a) ###
Absolute value of a.

### cos(angle) ###
Cosine of angle.

### exp(a) ###
Raise the base of the natural logarithm to the power a, that is, e`^`a.

### gaussian(dimension) ###
Returns a random draw from a Gaussian distribution with mean 0 and variance 1. See uniform().<br>dimension – Number of elements in resulting vector. If 1, then returns a scalar. If 2 or greater, then returns a vector. Default is 1.

### grid(i,nx,ny,nz) ###
Returns a point in space as a 3-vector. Output is scaled to fit in a unit cube.

* i -- the index of the current element.
* nx,ny,nz -- the number of elements along each dimension. Default is 1.

This function assumes you are tessellating a region of space by equal-sized blocks, and that each element is at the center of its block. Thus, grid($index,10) would produce x coordinates: 0.05,0.15,0.25...,0.95. (Without additional parameters, the y and z coordinate would both be 0.5.) You may multiply the output of grid() by a matrix or add an offset vector to obtain other patterns.

If you wish to achieve a different ordering of the dimensions (for example z-major) then multiply by a permutation matrix.

### image("filename",x,y,color,mode) ###
Reads a 2D pixel raster from the file, and returns the value at the given location in the given color channel.

* filename -- The image file may be in a range of common formats. Each backend defines which formats it can support.

* x,y -- Relative to upper-left corner, increasing downward and to the right. x is horizontal position and y is vertical position. Pixels are mapped to a unit square, such that x and y are both in [0,1]. The return value is interpolated between the nearest neighbors. Any access outside of [0,1] returns the nearest interpolated value along the edge of the image.

* color -- May be string or an integer index.

  - integer -- Starts at zero and refers to the color channels in a format-specific manner. If the image is hyperspectral, then the index may far exceed 3 or 4 and still refer to a legitimate channel.
  - string -- Names a color channel. If the name is ambiguous, then the system picks the most likely color model for the channel name. The color model can also be specified explicitly by naming it, followed by a colon, followed by the name of the channel. For example, "RGB:G". If the channel name is ambiguous or unavailable, the system returns a monochrome value. Note that "Y" is the preferred channel name for monochrome.
    + "R", "G", "B", "A" -- channels from RGB format, possibly including alpha.
    + "Y", "U", "V" -- Respectively, the three channels in the YUV format used in most video.
    + "X", "Y", "Z" -- Perceptual XYZ model.
    + "H", "S", "V" -- Hue, saturation, value.

* mode -- "raw" causes this function to interpret x and y as integers in [0,width-1] and [0,height-1] respectively.

### input("filename",line,column,mode) ###
Retrieves a value from the named file, or from standard input (stdin) if filename is the empty sting. This function is designed for streaming input, so it only reads the file in the forward direction. The stream must be formatted as a row of numbers separated by tab characters and terminated by the OS-specific combination of NL and CR characters. A column may be empty (a tab character may be followed immediately by another tab), in which case the effective value is 0.

* line -- indicates number of line terminations (CR/NL combinations) that must precede the current row of data. It starts at zero and increase monotonically. Passing a number less than or equal to the previous value retrieves the same line from the file (no movement). Passing a number greater than the previous value cause the system to read forward until the requested line is received. In general, the passed value will be truncated to the integer less than or equal to it. If you wish to retrieve a new line per time step of the simulation, pass round($t/$t').

* column -- indicates position within the row of data. The default mode is to abstract away specific columns, and instead interpolates values as if they are positioned on a line between 0 and 1. Any access outside [0,1] returns the first or last column, respectively. If there are no columns (or file could not be opened), returned value is 0. Column may also be a string, in which case the system will try to match the name to parsed column headers. If this fails, the return value is 0.

* mode -- quoted string containing a comma-separated list of mode flags:

  - "raw" -- causes this function to interpret column value as integer index in [0,columns-1]. Access outside [0,columns-1] will return the first or last column, respectively.

  - "time" -- causes line to be interpreted as a number of seconds. If the input file has labeled columns, then a column named "$t" is used. Otherwise, the first column is used. The time column must increase monotonically.

### matrix("filename",row,column,mode) ###
Retrieves a matrix element from the named file. The elements are mapped to a unit square, such that row and column are both in [0,1]. The return value is interpolated between the nearest neighbors. Any access outside of [0,1] returns the nearest interpolated value along the edge of the matrix.

Passing "raw" for the mode causes this function to interpret row and column as integers in [0,rows-1] and [0,columns-1] respectively. Default value is "", which results in the behavior described above.

Several different matrix file formats are automatically recognized. In general, the backend will cache the matrix to minimize access time.

### norm(n,A) ###
The n-norm of the matrix A as if it were unwound to a vector.

* 0 -- Counts the number of nonzero elements.
* 1 -- "Manhattan distance"
* 2 -- "Euclidean distance"
* INFINITY -- Finds the maximum of the absolute values.
* Any other positive n -- (sum abs(a)<sup>n</sup>)<sup>1/n</sup>

### output("filename",expression,"column name") ###
Writes the value of expression to an output stream. Also returns the value of expression, so a call to output() may be embedded in a larger expression. Output is organized as a table, where columns are separated by tabs, and rows end with the operating-system-specific combination of CR and LF. Each row contains all the values output in a given simulation cycle.

The Internal backend (reference implementation) aims for sparsity. Columns headings are output in the cycle they first appear, so there may be several headers in the output file. $t is automatically added as the first column, and its presence (rather than a numeral) indicates a header row. Previously emitted column headings will not be repeated. Other backends may have different behavior. In general, they should output a header row at some point during the run, and include a time indication as the first column.

* filename -- Path to the file being written. If this parameter is "", or simply omitted, then output goes to standard-out.

* expression -- Evaluated to a number for the given column.

* column name -- Associates this output() call with a specific column in the table. The association remains fixed for the remainder of the simulation. If not specified, the associated column in the table gets an automatically-generated unique name based on part names and indices. The backend is only required to evaluate a column name specification once. If two different output() calls use the same column name, they may or may not be folded into a single column, depending on the backend.

Both the first and last parameters may be omitted, so in the simplest case one may say: output(expression)

### pulse(x,width,period,rise,fall) ###
Generate square and triangular waves. Returns values in [0,1]. Exact shape of wave depends on input parameters.

* x – Independent variable. In practice this is time or some function thereof. First rise starts at 0. Any negative value results in an output of 0.

* width – Time from end of rise to start of fall. That is, how long the output remains at 1.

* period – Amount of time between start of rise in one cycle and start of rise in next cycle. If 0, does not repeat. Default is 0.

* rise – How long for output to change from 0 to 1. Default is 0 (instantaneous).

* fall – How long for output to change from 1 to 0. Default is 0 (instantaneous).

### round(a) ###
Returns the integer closest to a, with ties going to the integer closest to positive infinity.

### height("filename") ###
Interprets the given file as a 2D raster and returns the vertical size.

* image -- Height of the picture in pixels.
* video -- Height of the picture in pixels for the selected or default stream. Some video streams can change picture size during playback, so this function will reports the size of the most recently read image.
* matrix -- Rows count.
* data stream -- Can't be determined, so returns 1.

### sin(angle) ###
Sine of angle.

### tan(angle) ###
Tangent of angle.

### uniform(dimension) ###
Returns a random number in [0,1] with uniform distribution. See gaussian().

* dimension – Number of elements in resulting vector. If 1, then returns a scalar. If 2 or greater, then returns a vector. Default is 1.

### video("filename",time,x,y,color,mode) ###
Reads a 2D pixel raster from an image sequence at the given time, and returns the value at the given location in the given color channel.

* filename -- The video file may be in a range of common formats. Each backend defines which formats it can support.

* time -- Based on presentation time stamps in the video file. The first frame is fixed at time 0, and all subsequent frames are relative to that. Given two subsequent frames A and B, with presentation time stamps a and b, frame A will be returned for the entire period [a,b).

* x,y -- Relative to upper-left corner, increasing downward and to the right. x is horizontal position and y is vertical position. Pixels are mapped to a unit square, such that x and y are both in [0,1]. The return value is interpolated between the nearest neighbors. Any access outside of [0,1] returns the nearest interpolated value along the edge of the image.

* color -- May be string or an integer index.

  - integer -- Starts at zero and refers to the color channels in a format-specific manner. If the image is hyperspectral, then the index may far exceed 3 or 4 and still refer to a legitimate channel.
  - string -- Names a color channel. If the name is ambiguous, then the system picks the most likely color model for the channel name. The color model can also be specified explicitly by naming it, followed by a colon, followed by the name of the channel. For example, "RGB:G". If the channel name is ambiguous or unavailable, the system returns a monochrome value. Note that "Y" is the preferred channel name for monochrome.
    + "R", "G", "B", "A" -- channels from RGB format, possibly including alpha.
    + "Y", "U", "V" -- Respectively, the three channels in the YUV format used in most video.
    + "X", "Y", "Z" -- Perceptual XYZ model.
    + "H", "S", "V" -- Hue, saturation, value.

* mode -- "raw" causes this function to interpret x and y as integers in [0,width-1] and [0,height-1] respectively.

### width("filename") ###
Interprets the given file as a 2D raster and returns the horizontal size.

* image -- Width of the picture in pixels.
* video -- Width of the picture in pixels for the selected or default stream. Some video streams can change picture size during playback, so this function will reports the size of the most recently read image.
* matrix -- Column count.
* data stream -- Number of columns seen so far.
