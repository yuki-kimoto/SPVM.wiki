### Why SPVM floating point literal is differenct from C floatin point literal in 32bit CPU

SPVM uses C functions `strtof` and `strtod` to produce a floating point from SPVM floating point literal.

But the functions to produce a floating point can be different in `strtof`(or `strtod`) and C floating point literal.

See the following article about the reason. This is Windows document, but the reason is the same as on Linux.

https://learn.microsoft.com/en-us/cpp/c-runtime-library/floating-point-support?view=msvc-170

