Explains recommended practice.

## The type of a boolean field.

A boolean field that stores 1 or 0 can represented by `byte` type or `int` type. 

```
# Recommened
has flag : byte;

# Not recommened
has flag : int;
```

`byte` type is recommended.

The reason is that `byte` type is smaller and classes contained in SPVM distribution are writen as the same practice.

