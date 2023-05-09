## Requirements to make a class immutable.

- All class variables are private.
- All class variables are immutable.
- No methods other than the INIT block to set class variables.
- the `INIT` block (the `INIT` method) is not called except in the `INIT` block.
- All fields are private.
- All fields are immutable.
- No methods other than the constructor to set fields.

Most <a href="https://metacpan.org/dist/SPVM/view/lib/SPVM/Document/Modules.pm">standard modules</a> are implemented by the avobe requirements.

## Requirements to make the program thread-safe.

- The all methods in an immutable class is thread-safe.
- The methods that update class variables are <b>not</b> thread-safe. A lock is needed to make the method thread-safe.
- The methods that update fields are <b>not</b> thread-safe. A lock is needed to make the method thread-safe.

## Methods that are not thread-safe

- The set_value method in the Mutable::Byte class.
- The set_value method in the Mutable::Short class.
- The set_value method in the Mutable::Int class.
- The set_value method in the Mutable::Long class.
- The set_value method in the Mutable::Float class.
- The set_value method in the Mutable::Double class.
- <a href="https://metacpan.org/pod/SPVM::Sys::IO#readdir">The readdir method in the Sys::IO class</a>.
- The methods of the ByteList class that update fields.
- The methods of the ShortList class that update fields.
- The methods of the IntList class that update fields.
- The methods of the LongList class that update fields.
- The methods of the FloatList class that update fields.
- The methods of the DoubleList class that update fields.
- The methods of the List class that update fields.
- The methods of the StringList class that update fields.
- The methods of the StringBuffer class that update fields.


