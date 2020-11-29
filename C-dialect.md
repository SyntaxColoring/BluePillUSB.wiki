This project is written in standard C11, with the following exceptions:

- We assume `char`s are ASCII.
- We rely on the compiler being able to pack structs, compatible with GCC's `__attribute(whatever)__`.
	- Is this worthwhile?  We'd need to specify endianness too.  Bitmask serdes isn't THAT verbose, it will be optimized out, and it will always do the right thing.  Let's just do that.