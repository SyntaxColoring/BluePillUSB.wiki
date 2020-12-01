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

- Reading the spec
    - It's not your fault if it doesn't make sense.
    - Don't attempt to read the spec cover-to-cover.  The USB spec is massive, so this seems daunting.  But in fact, it's not too bad once you know which parts are relevant to you.  This project intentionally focuses on one slice.
    - The USB spec is—like many specs, I'm sure—not a document that I consider well-written. A well-written document should be thoughtful in the order in which it presents concepts. It's possible to do this without compromising its brevity or its utility as a hard reference. Instead, in USB, the concepts' first references are often vague and tautological, and you have to bounce around the document to build a model
    - Develop an intuition for when to switch between depth-first and breadth-first, and when to shortcut around the whole thing by Googling and getting knowledge from Stack Overflow answers.  I'm generally mistrustful of authoritative-looking SO answers that don't actually convey any authority, so I thought this was cheating for a while, but it's not.  Just insist that they cite sources, and check those sources.
    - It's hard to absorb details if you don't know why they're being given to you.  Try hopping up a level of abstraction.  This is an easy trap to fall into if you're hopping around the spec looking for just the parts that are relevant to you.
