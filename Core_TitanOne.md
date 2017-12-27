# About
Enables support for the [Titan One](https://www.consoletuner.com/) device.  
This is a USB dongle which can emulate almost any console controller. It can be controlled from a PC, plus you can plug a real controller into it and read from the real controller.  
Essentially it can provide two main benefits:  
* Allow UCR to control a console.  
* Allow remapping of a physical xbox controller (Because windows cannot natively see the the xbox controller plugged into the Titan, but UCR can)  
**NOTE:** UCR supports both reading and setting the state of the controller, but it is unable to switch which controller type is currently being emulated. You must handle this yourself through the consoletuner software (Or if on Auto-Detect, you may not need to bother).  

The main limitation of the Titan One is that the axis scales only have 101 units, so you lose a bunch of accuracy.  
The Titan Two (Which does not have this issue) is now in production though, but it currently lacks an API to hook into, but when it does, expect a Titan Two provider for UCR.

# Installation Requirements
1. You must own a Titan One device
2. The ConsoleTuner software must be installed (GTuner etc)

# Installation Procedure
None