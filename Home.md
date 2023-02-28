
## Adding Workflows of Github Actions for SPVM Modules

```
mkdir -p .github/workflows

# linux-ubuntu-latest
curl https://raw.githubusercontent.com/yuki-kimoto/SPVM/master/.github/workflows/linux-ubuntu-latest.yml > .github/workflows/linux-ubuntu-latest.yml

# linux-ubuntu-latest-32bit
curl https://raw.githubusercontent.com/yuki-kimoto/SPVM/master/.github/workflows/linux-ubuntu-latest-32bit.yml > .github/workflows/linux-ubuntu-latest-32bit.yml

# linux-ubuntu-latest-perl-5.8.9
curl https://raw.githubusercontent.com/yuki-kimoto/SPVM/master/.github/workflows/linux-ubuntu-latest-perl-5.8.9.yml > .github/workflows/linux-ubuntu-latest-perl-5.8.9.yml

# macos-latest
curl https://raw.githubusercontent.com/yuki-kimoto/SPVM/master/.github/workflows/macos-latest.yml > .github/workflows/macos-latest.yml

# windows-latest
curl https://raw.githubusercontent.com/yuki-kimoto/SPVM/master/.github/workflows/windows-latest.yml > .github/workflows/windows-latest.yml

# windows-2019
curl https://raw.githubusercontent.com/yuki-kimoto/SPVM/master/.github/workflows/windows-2019.yml > .github/workflows/windows-2019.yml

```

## Generating SPVM Modules

```
# Pure SPVM module
spvmdist  --name="Yuki Kimoto" --mail="kimoto.yuki@gmail.com" Foo

# Native C
spvmdist --native c --name="Yuki Kimoto" --mail="kimoto.yuki@gmail.com" Foo

# Native C++
spvmdist --native c++ --name="Yuki Kimoto" --mail="kimoto.yuki@gmail.com" Foo

# Only library files
spvmdist --only-lib-files --native c --name="Yuki Kimoto" --mail="kimoto.yuki@gmail.com" Foo lib

# Only library files, native C
spvmdist --only-lib-files --native c++ --name="Yuki Kimoto" --mail="kimoto.yuki@gmail.com" Foo lib

# Only library files, native C++
spvmdist --only-lib-files --name="Yuki Kimoto" --mail="kimoto.yuki@gmail.com" Foo lib

# Resource native C
spvmdist --native c --resource --name="Yuki Kimoto" --mail="kimoto.yuki@gmail.com" Foo

# Resource native C++
spvmdist --native c++ --resource --name="Yuki Kimoto" --mail="kimoto.yuki@gmail.com" Foo
```

## MSYS2

Building pure MinGW 64bit environment for Perl.

Package: [mingw-w64-x86_64-perl](https://packages.msys2.org/package/mingw-w64-x86_64-perl?repo=mingw64)

```
# perl
packman -S mingw-w64-x86_64-perl

# gcc
gcc --version

# make
mingw32-make
```
