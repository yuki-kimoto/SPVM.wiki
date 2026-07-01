`clang-cl` is an LLVM-based compiler driver that provides `cl` compatible command-line options and generates binary formats fully compliant with the Windows ABI.

## Install clang-cl

```
winget install LLVM.LLVM --accept-source-agreements --accept-package-agreements
```

## Add clang-cl directory to PATH

```
export PATH="$PATH:/c/Program Files/LLVM/bin"
```

