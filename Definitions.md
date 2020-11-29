## Host

Basically the big computer that you're plugging your USB thing into.  In more complex situations, the USB thing itself can *conditionally* act as the host.  This is called USB On-The-Go.
	
The IN and OUT directions are defined relative to the host.  For example, a device's USB IN traffic is actually going towards the host.


## Device

Colloquially, the phone or flash drive or whatever.  Opposite the host.  The spec itself defines this hilariously vaguely as "A logical or physical entity that performs a function" and recognizes that the term is kind of overloaded.
	
It also says "When used as a non-specific reference, a USB device is either a hub or a function."


## Function

A slightly more precise way to say what we usually mean when we say "a USB device."  The spec defines it as "A USB device that provides a capability to the host, such as an ISDN connection, a digital microphone, or speakers."

"However, a physical package may implement multiple functions and an embedded hub with a single USB cable. This is known as a compound device. A compound device appears to the host as a hub with one or more non-removable USB devices."


## Class

?


## Endpoint, pipe

Roughly analogous to network socket, connection.  Pipes and endpoints are unidirectional, but you can have an opposite pipe to the same-numbered endpoint in the opposite direction.
	
Endpoints are uniquely ID'd by (device ID, endpoint number, direction) tuple.
	
### "Stream" vs. "Message" pipe
?

### Control pipe, message pipe, default pipe
?

"All USB devices must support a specially designated pipe at endpoint zero to which the USB device’s USB control pipe will be attached. All USB devices support a common access mechanism for accessing information through this control pipe."


## Compound vs. composite device

Compound: Multiple functions combined with a hub in a single physical package.

Composite: Multiple interfaces controlled independently of each other.

## Active, suspend, sleep

?

## Low-speed, full-speed, high-speed

?


## Interface

Per fig. 5-9 a function is a "collection of interfaces" but does that make sense?

"Interfaces are views to the function" ???

"Within a single configuration, a device may support multiple interfaces. An interface is a related set of endpoints that present a single feature or function of the device to the host. The protocol used to communicate with this related set of endpoints and the purpose of each endpoint within the interface may be specified as part of a device class or vendor-specific definition."
	
### Alternate settings

Only one alternate setting within an interface can be active at once.
	
Multiple interfaces can be active at once.
	
Relationship between device classes and this isn't made clear until you read the device descriptor spec, but it turns out interfaces can either be independent (e.g. implementing different classes, like a keyboard and a trackball), or aggregated together with some meaning dependent on the device class spec.

## Transfers and transfer types

?


## Configuration (noun)

See 9.2.3.

## "Stages"

keep getting referenced in 9.2
