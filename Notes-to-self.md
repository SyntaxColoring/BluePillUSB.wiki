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




# USB vendor ID

Probably just use a null vendor ID, but point people to http://pid.codes/ if they care.

Or use http://pid.codes/1209/0001/
