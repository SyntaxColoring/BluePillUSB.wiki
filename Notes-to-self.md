# Terminology
* Pipe (including "control pipe") vs. endpoint?
  * Interface vs. function vs. device vs. configuration vs. class...
    * https://stackoverflow.com/questions/33103711/whats-difference-between-configuration-and-interface-in-usbdevice#:~:text=2%20Answers&text=A%20USB%20device%20has%20a,needed%20to%20set%20it%20up.&text=You%20can%20think%20of%20an,a%20feature%20of%20the%20device.
  * vs. "alternate setting"???


# USB implementation notes

Map out the state machine based on packets received and sent. When I receive X, I need to do Y.