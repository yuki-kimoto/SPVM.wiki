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