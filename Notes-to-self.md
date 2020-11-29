# To do

* Add ABI resources to the readme

# Terminology
* Pipe (including "control pipe") vs. endpoint?
  * Interface vs. function vs. device vs. configuration vs. class...
    * https://stackoverflow.com/questions/33103711/whats-difference-between-configuration-and-interface-in-usbdevice#:~:text=2%20Answers&text=A%20USB%20device%20has%20a,needed%20to%20set%20it%20up.&text=You%20can%20think%20of%20an,a%20feature%20of%20the%20device.
  * vs. "alternate setting"???


# USB implementation notes

Map out the state machine based on packets received and sent. When I receive X, I need to do Y.

# C or C++?

I want constructors.

Investigate how hard it would actually be to support C++.  Check the ABI spec.
Ugh.  Looks hard.  Classes aren't too hard, but RTTI and exceptions and other junk seem prohibitively messy and cargo-culty.  Better stick with C.

Or V?
Or ATS?
Or Nim?

# Logging

- Collection of global logging functions.
	- For simplicity, forego format strings.  Use separate functions instead.
	- e.g. log_string(), log_signed(), log_unsigned_hex()...
	- Expect log_init(logging_backend) to have been called.  
		- logging_backend is a UART.  Or a lambda that opaquely writes a char.
		- Logs attempted before log_init() is called are dropped.

# Peripherals

- UART class.
	- Construct with a baud rate, and a port number?
		- Problem.  C++ global variables don't have a defined construction order.  We have to assume that all peripherals are sensitive to when they're initialized, especially because of things like the clock.  Will it be okay to initialize this as a main() local?
			- I guess where this would break down is 

- Global clock state, and associated config functions?
	- Specify in the clock docs that clock_init() or whatever MUST be called before any other peripherals?
	- Also specify that it's a bad idea to call it more than once?

- Flash storage

- Interrupt registration

- Okay, how would I implement all this if I HAD to use C and didn't have classes?


# Interrupts

Seems like it would be smart to follow the Posix signals model.
That is, interrupts can only do very very few things, like set an atomic flag.

This avoids having to either:
	- Exhaustively specify and audit what functions are and aren't allowed to be called from interrupts.  (Like printf().)  It could get subtle!
	- Deal with subtle bugs because interrupts happened when we weren't expecting them to.

Instead, we just say everything except modifying the atomic flag is disallowed.


# Test strategy


## Driver code

Don't try to unit-test the lowest-level driver code.  The tests will just be a mirror image of the code.  e.g. GPIO reset writes a 1 to 0x1234, and the unit test tests that you write a 1 to 0x1234.  Why bother?

It's unlikely that this code is "implemented wrong."  It's more likely that it's correctly implementing the wrong thing.  Like it writes to the wrong register address.  Or it misunderstands how to operate a peripheral.

However, we have to be disciplined.  If we're claiming that this layer is so low that it's pointless to test, then we actually have to keep it that low.  No cleverness allowed in register-level routines.  Map to the reference manuals as close as possible.

Some drivers might need an upper layer to make them suitably abstract for calling code.  Consider unit testing those.

Consider an automated test bench to exercise these things.  When the project is near done, this could use some 3rd party storage testing tool, to test actual reads and writes.  But in the development stages, it might need to be broken into stages that exercise peripherals individually.  Maybe controlled over a stupid-simple serial protocol.

## Higher-level code

Platform-agnostic algorithmic stuff should be unit-tested.  More stuff can be lifted up to this layer than might be immediately apparent.  For example, USB can be implemented à la Trio: "give me a byte array and I'll tell you how to respond to it."

## Other things to look into

- API fuzz testing
	- libFuzzer
	- DeepState
- Sanitizers
- Check how Trio does testing

# USB vendor ID

Probably just use a null vendor ID, but point people to http://pid.codes/ if they care.

Or use http://pid.codes/1209/0001/

# C dialect

This project is written in standard C11, with the following exceptions:

- We assume `char`s are ASCII.
- We rely on the compiler being able to pack structs, compatible with GCC's __attribute(whatever)__.
	- Is this worthwhile?  We'd need to specify endianness too.  Bitmask serdes isn't THAT verbose, it will be optimized out, and it will always do the right thing.  Let's just do that.


# How to implement a USB mass storage device from scratch (kinda)

- Prerequisites
    - Working knowledge of how networking works.  Sockets, connections, packets.

- Purpose
	- Embedded development is fun!
	- Exercise in grokking a standard.
	- Good TDD challenge.
	- Audience
		- People like me: people who are comfortable with embedded development (or comfortable learning it as they go along), but who know jack shit about USB internals.  We won't go over how to use your microcontroller's memory-mapped I/O ports, but we will go over how to do useful things with them.

- Resources
	- The letter of the law (just the official standards)
		- If you want to try to push yourself to see how far you can get on your own
		- Unicode ECN
	- More pedagogical resources
		- Beyond Logic's USB in a Nutshell
		- USB Made Easy
		- This guide, I hope.  :)
		- https://microchipdeveloper.com/usb:reset-suspend-resume

- Why "kinda"?
	- I'm not implementing electrical-level stuff.  Or bit-stuffing stuff.  This stuff is usually handled by the USB peripheral on your µC.
	- Assume we're sending and receiving the logical/abstract *packets.*
		- What this means will become more clear as we learn more about the protocol.
			- TODO: Is there a better way to structure the article that avoids this messiness?

- The USB spec is massive, so this seems daunting.  But in fact, it's not too bad once you know which parts are relevant to you.

- USB protocol level
	- Interfaces, pipes, configurations...
		- Don't be abstract!

- Mass storage class
	- USB takes advantage of existing command sets instead of reinventing the wheel.
	- The mass storage class is basically just a thin wrapper.
	- One more layer of configuration: *logical units.*  I don't use them.

- SCSI

- Tips on testing your implementation
	- Trio-style protocol library

- Recommended milestones
	- Get comfortable on your board (logging, debugging, unit testing, whatever)
	- Identify as a USB device
	- Identify as a mass storage device and error out on all SCSI commands?
