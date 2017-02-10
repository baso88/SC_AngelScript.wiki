Some functions and methods in Angelscript support the use of variable arguments. This allows you to pass a variable number of arguments to the function or method.

### [](#using-varargs)Using varargs

Using varargs is mostly the same as using regular arguments, but there are some things to be aware of.

When you pass reference types to varargs functions, make sure to convert it into a handle using `@obj`. Otherwise Angelscript will attempt to copy construct it.

### [](#maximum-number-of-arguments)Maximum number of arguments

The maximum number of arguments is currently **8**.