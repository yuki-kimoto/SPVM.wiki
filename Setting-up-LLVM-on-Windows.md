`clang-cl` and `lld-link` is an LLVM-based compiler and linker that provides `cl` and `link` compatible command-line options and generates binary formats fully compliant with the Windows ABI.

## Install LLVM

```
winget install LLVM.LLVM --accept-source-agreements --accept-package-agreements
```

## Add LLVM directory to PATH

Add LLVM directory to PATH environment variable to use `clang-cl` and `lld-link` commands.

```
echo 'export PATH="$PATH:/c/Program Files/LLVM/bin"' >> ~/.bashrc

source ~/.bashrc


```

