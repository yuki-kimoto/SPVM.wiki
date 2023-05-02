## MinGW

### printf, sprinf, etc

Older versions of MinGW outputs 3 digits exponent format of the `printf` function, such as `+003`. This is not compliant to C11. `+03` is compliant to C11.

https://sourceforge.net/p/mingw-w64/bugs/732/

Windows 2019 of Github Action have this old version MinGW.

When testing on Windows 2019, Upgrading MinGW is required.

```
choco upgrade mingw
```

SPVM supports MinGW v8.1.0+.


