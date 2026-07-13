CDB is a command line debbuger for MSVC(Microsoft Visual C++).

## How to install CDB

Download Windows SDK installer from the following site.

https://learn.microsoft.com/en-us/windows/apps/windows-sdk/downloads

Click the installer. Check only "Debugging Tools for Windows". Click "Install".

## Search cdb command

```
find /c -name "cdb.exe" 2>/dev/null
```

Output result:

```
/c/Program Files (x86)/Windows Kits/10/Debuggers/arm64/cdb.exe
/c/Program Files (x86)/Windows Kits/10/Debuggers/x64/cdb.exe
/c/Program Files (x86)/Windows Kits/10/Debuggers/x86/cdb.exe
```

## Add cdb directory to PATH

```
echo 'export PATH="$PATH:/c/Program Files (x86)/Windows Kits/10/Debuggers/x64"' >> ~/.bashrc

source ~/.bashrc


```

## Run cdb for a test program

```
# -lines: load source line info
# -c: execute commands at startup
# l+s: enable source mode
# l+o: enable source line info
# l+l: display line numbers
# l+t: enable source code display
make && cdb -lines -c "l+s;l+o;l+l;l+t;" perl -Mblib t/06_module/Fn.t
```

## Add an alias for complex cdb command

```
alias cdb='cdb -lines -c "l+s;l+o;l+l;l+t;"'
```

Write it to `.bashrc`:

```
echo "alias cdb='cdb -lines -c \"l+s;l+o;l+l;l+t;\"'" >> ~/.bashrc

source  ~/.bashrc
```

## Running and Debugging with CDB

```
# 1. Run the program until it crashes
g

# 2. Display the stack backtrace to identify the failing code path
k

# 3. Switch to the frame where the fault occurred (e.g., frame 0)
.frame 0

# 4. Inspect variables in the current scope
dv
```
