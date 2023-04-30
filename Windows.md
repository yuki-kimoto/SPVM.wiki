## MinGW

### printf, sprinf, etc

Older versions of MinGW have exponent digit format of the `printf` function when it is 3 digits, such as `+003`. This is not compliant to C11. `+03` is compliant to C11.

https://sourceforge.net/p/mingw-w64/bugs/732/

Windows 2019 of Github Action have this old version MinGW.





