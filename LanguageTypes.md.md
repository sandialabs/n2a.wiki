# Types #

**number** – Floating point value. The precision is determined by the backend, and in some case may be specified by the user. All computation is done in this format. In particular, integer and Boolean values are treated as floats. Boolean true is 1 and false is 0.

**matrix** – A 2D raster of numbers. Used primarily for specifying and manipulating coordinates. A matrix constant has the following format: [1,2,3; 4,5,6; ...]. Rows are separated by semicolons. Values within a single row are separated by commas. The column count in the matrix is determined by the longest row. Any unspecified values in a row are treated as zero. Access an element of a matrix variable with the form A(row,column), where "A" is the name. Access the first or only column with the form A(row).

**instance** – A pointer to a part as it exists at runtime. An "alias" in a connection is a variable of this type. Instances are ordered, such that all the relational operators (<,<=,==,!=,>=,>) have meaning. No other operators are allowed.

**string** – Text appearing "inside quote marks". All non-equation attributes are treated as strings. Some functions require string parameters, such a file name or column label. Strings are capable of limited operations with other types. For example, "thing"+3 will result in "thing3". If a string is on the left, only concatenation (+) is allowed. If a string is on the right, then it will be converted into a type compatible with the value on the left, and any operation of that type is allowed.