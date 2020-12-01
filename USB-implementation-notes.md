Map out the state machine based on packets received and sent. When I receive X, I need to do Y.

* It's my responsibility to initialize my MCU's USB peripheral to listen on address 0 and endpoint 0.
* Apparently the USB host can reset a device's USB interface.  On my MCU, the USB peripheral relays a "reset" interrupt, I think, which signals that it has reset itself as if the MCU were just powered on.  It's my responsibility to reinitialize it.
* "After the device has been powered, it must not respond to any bus transactions until it has received a reset from the bus"
