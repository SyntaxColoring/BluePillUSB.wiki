# Driver code

Don't try to unit-test the lowest-level driver code.  The tests will just be a mirror image of the code.  e.g. GPIO reset writes a 1 to 0x1234, and the unit test tests that you write a 1 to 0x1234.  Why bother?

It's unlikely that this code is "implemented wrong."  It's more likely that it's correctly implementing the wrong thing.  Like it writes to the wrong register address.  Or it misunderstands how to operate a peripheral.

However, we have to be disciplined.  If we're claiming that this layer is so low that it's pointless to test, then we actually have to keep it that low.  No cleverness allowed in register-level routines.  Map to the reference manuals as close as possible.

Some drivers might need an upper layer to make them suitably abstract for calling code.  Consider unit testing those.

Consider an automated test bench to exercise these things on real hardware.  When the project is near done, this could use some 3rd party storage testing tool, to test actual reads and writes.  But in the development stages, it might need to be broken into stages that exercise peripherals individually.  Maybe controlled over a stupid-simple serial protocol.


# Higher-level code

Platform-agnostic algorithmic stuff should be unit-tested.  More stuff can be lifted up to this layer than might be immediately apparent.  For example, USB can be implemented à la Trio: "give me a byte array and I'll tell you how to respond to it."

## Other things to look into

- API fuzz testing
	- libFuzzer
	- DeepState
- Sanitizers
- Check how Trio does testing