This guide explains how to set up SPVM using Git Bash, Strawberry Perl, MinGW, Visual Studio Build Tools, and CDB. It also covers LLVM integration.

## Install Strawberry Perl, Git, and Visual Studio Build Tools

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

## Git Settings

On Git Bash:

```
# Disable automatic CRLF conversion to keep line endings as-is
git config --global core.autocrlf false

# Prevent Git from quoting non-ASCII filenames in the output
git config --global core.quotepath false
```

## How to use Straberry Perl on Git Bash

On Git Bash:

```
find /c -maxdepth 6 -name perl.exe 2>/dev/null
```

The following instructions assume that your Perl executable is located at:

```
/c/Strawberry/perl/bin/perl.exe
```

Add Strawberry Perl `bin` directory to the head of `PATH` environment variable.

```
echo 'export PATH="/c/Strawberry/perl/bin:$PATH"' >> ~/.bashrc
```

Add `make` alias for `gmake`.

```
echo "alias make='gmake'" >> ~/.bashrc
```

Add alias for perldoc.

```
echo "alias perldoc='perldoc.bat'" >> ~/.bashrc
```

Reflect `~/.bashrc`:

```
source ~/.bashrc
```

Check Perl version.

```
perl -v
```

Output Example:

```
Summary of my perl5 (revision 5 version 42 subversion 0) configuration:

  Platform:
    osname=MSWin32
    osvers=10.0.26100.4652
    archname=MSWin32-x64-multi-thread
    uname='Win32 strawberry-perl 5.42.0.1 # 05:37:25 Fri August 01 2025 x64'
```

Install SPVM.

```
cpanm -v SPVM
```

Check `spvm` and `spvmcc`.

```
spvm -v

spvmcc -v
```

## Use CDB on Windows

CDB is a CUI debugger for Visual Studio on Windows, equivalent to GDB for gcc on Linux. You can easily inspect stack traces and variable values when a segmentation fault occurs.


At first, you set up CDB on Windows. After that, you can use `cdb` commands.

[[Setting up CDB on Windows|CDB]]

You need to add `--debug` option to Makefile.PL for `cdb` to see detailed debug information .

```
perl Makefile.PL --msvc --debug
```

## Use LLVM on Windows

At first, you set up LLVM on Windows. After that, you can use `clang-cl` and `lld-link` commands.

[[Setting up LLVM on Windows]]

You can override the default `cl` and `link` with `clang-cl` and `lld-link` in Makefile.PL.

```
perl Makefile.PL --msvc --cc=clang-cl --ld=lld-link
```

