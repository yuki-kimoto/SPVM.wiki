## MinGW

### printf, sprinf, etc

Older versions of MinGW outputs 3 digits exponent format of the `printf` function, such as `+003`. This is not compliant to C11. `+03` is compliant to C11.

https://sourceforge.net/p/mingw-w64/bugs/732/

Windows 2019 of Github Action have this old version MinGW.

When testing on Windows 2019, Upgrading MinGW is required.

```
choco upgrade mingw
```

SPVM supports MinGW v8.1.0+. Otherwise the tests prints warnings.

```
[Warning]1.23456e+008 is not C11 compliant. 1.23456e+08 is correct. MinGW version is maybe lower than v8.1.0
  at t/02_vm/lib/SPVM/TestCase/TypeConversion.spvm line 619
[Warning]1.23456e-008 is not C11 compliant. 1.23456e-08 is correct. MinGW version is maybe lower than v8.1.0
  at t/02_vm/lib/SPVM/TestCase/TypeConversion.spvm line 626
[Warning]1.23456e+008 is not C11 compliant. 1.23456e+08 is correct. MinGW version is maybe lower than v8.1.0
  at t/02_vm/lib/SPVM/TestCase/TypeConversion.spvm line 633
[Warning]1.23456e-008 is not C11 compliant. 1.23456e-08 is correct MinGW version is maybe lower than v8.1.0
  at t/02_vm/lib/SPVM/TestCase/TypeConversion.spvm line 640
[Warning]1.23456e+018 is not C11 compliant. 1.23456e+18 is correct. MinGW version is maybe lower than v8.1.0
  at t/02_vm/lib/SPVM/TestCase/TypeConversion.spvm line 647
[Warning]1.23456e-018 is not C11 compliant. 1.23456e-18 is correct. MinGW version is maybe lower than v8.1.0
  at t/02_vm/lib/SPVM/TestCase/TypeConversion.spvm line 654
[Warning]1.#INF is not C11 compliant. inf is correct. MinGW version is maybe lower than v8.1.0
  at t/02_vm/lib/SPVM/TestCase/TypeConversion.spvm line 661
[Warning]-1.#INF is not C11 compliant. -inf is correct. MinGW version is maybe lower than v8.1.0
  at t/02_vm/lib/SPVM/TestCase/TypeConversion.spvm line 672
```

## Visual Studio

A guide to building Windows applications with Strawberry Perl, spvmcc, and Visual Studio.

### Install Strawberry Perl, Git, and Visual Studio Build Tools

On Windows Power Shell:

```
# Update winget sources
winget source update

# Install Strawberry Perl
winget install --id StrawberryPerl.StrawberryPerl --exact --accept-source-agreements
winget list --id StrawberryPerl.StrawberryPerl --exact

# Install Git
winget install --id Git.Git --exact --accept-source-agreements
winget list --id Git.Git --exact

# Install Visual Studio 2022 Build Tools
winget install --id Microsoft.VisualStudio.2022.BuildTools --exact --override "--add Microsoft.VisualStudio.Workload.VCTools --includeRecommended --passive"
winget list --id Microsoft.VisualStudio.2022.BuildTools --exact
```

### Git Settings

On Git Bash:

```
# Disable automatic CRLF conversion to keep line endings as-is
git config --global core.autocrlf false

# Prevent Git from quoting non-ASCII filenames in the output
git config --global core.quotepath false
```

### How to find Straberry Perl on Windows

On Git Bash:

```
find /c -maxdepth 6 -name perl.exe 2>/dev/null
```

The following instructions assume that your Perl executable is located at:

```
/c/Strawberry/perl/bin/perl.exe
```

If your environment is different, please set the `STRAWBERRY_PERL_EXE` environment variable to your specific path:

```
export STRAWBERRY_PERL_EXE="/your/custom/path/to/perl.exe"
```

### Generating Commands to Execute Strawberry Perl on Git Bash

```
cat << 'EOF' > ./win && chmod +x ./win
#!/bin/bash

# Use STRAWBERRY_PERL_EXE if set, otherwise use default path
PERL_EXE="${STRAWBERRY_PERL_EXE:-/c/Strawberry/perl/bin/perl.exe}"

# Extract base directory (e.g., /c/Strawberry)
# Assumption: bin/perl.exe is 2 levels deep from the perl directory
BASE_DIR=$(dirname "$(dirname "$(dirname "$PERL_EXE")")")

# Construct Strawberry Perl paths
STRAWBERRY_PATHS="$BASE_DIR/perl/site/bin:$BASE_DIR/perl/bin:$BASE_DIR/c/bin"

# Prioritize paths and execute command
PATH="$STRAWBERRY_PATHS:$PATH" "$@"
EOF
```

You can use perl and commands on Strawberry Perl.

```
./win perl -v

./win cpanm -v SPVM

./win spvm myapp.spvm

./win spvmcc myapp.spvm
```

### How to Find Microsoft Visual C++ Compiler

```
find "/c/Program Files/Microsoft Visual Studio" "/c/Program Files (x86)/Microsoft Visual Studio" -name cl.exe 2>/dev/null | \
perl -e '
    # Get architecture (e.g., x86_64, aarch64)
    $arch = `uname -m`; chomp $arch;
    
    # Map uname to MSVC path string
    $target = ($arch =~ /x86_64/) ? "Hostx64/x64" : 
              ($arch =~ /aarch64/) ? "Hostarm64/arm64" : "Hostx86/x86";

    while(<>) {
        if (index($_, $target) != -1) {
            # Convert to Windows path and print first match
            s|^/([a-z])/|$1:/|i; s|/|\\|g; print; exit;
        }
    }
'
```

Ouput Example:

```
c:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\Tools\MSVC\14.44.35207\bin\Hostx64\x64\cl.exe
```


