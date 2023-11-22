## MSYS2

Building pure MinGW 64bit environment for Perl.
### Shell

Run `MSYS2 MinGW 64bit` shell (Not `MSYS2 MSYS` shell). 

### Update packman repository

```
pacman -Syu
```

### Vim

```
pacman -S vim
```

### gcc

By this, `gcc` command uses  `/mingw64/bin/gcc`

```
pacman -S mingw-w64-x86_64-toolchain

gcc

which gcc
```

### make

Use `mingw32-make` instead of `make`

```
mingw32-make
```

`vim ~/.bashrc`

```
alias make='mingw32-make'
```

### perl

Install `mingw-w64-x86_64-perl`. By this, `perl` command uses `/mingw64/bin/perl`.

```
pacman -S mingw-w64-x86_64-perl

perl -v

which perl
```

### vim

Enable paste

`vim ~/.vimrc`

```
set mouse-=a
```

### cpanm

```
cpan App::cpanminus
```


From <a href="https://github.com/mintty/mintty/issues/849">Copy and Paste from Vim</a>