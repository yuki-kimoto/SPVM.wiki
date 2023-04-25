## Requirements to make the program thread-safe.

Requirements to make the program thread-safe.

- All class variables are private.
- No methods other than the INIT block to set class variables.
- the `INIT` block (the `INIT` method) is not called except for the `INIT` block.
- All fields are private.
- No methods other than the constructor to set fields.

All <a href="https://metacpan.org/dist/SPVM/view/lib/SPVM/Document/Modules.pm">standard modules</a> are implemented by the avobe requirements. If the avobe requirements are not met, it is bugs. If backward compatibility is broken, it will be fixed.

## Methods that are not thread-safe

- <a href="https://metacpan.org/pod/SPVM::Sys::IO#readdir">the readdir method in the Sys::IO class</a>. 

