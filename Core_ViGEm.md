# About
Enables emulation of virtual gamepads using Nefarius' Bus Driver from his [ViGEm](https://github.com/ViGEm/ViGEmBus) suite.  
Currently only Xbox360 and DualShock4 are supported, but theoretically it can emulate anything.  

# Installation Requirements
Admin Rights  
Command-line usage  

# Installation Procedure
Install ViGEm using [the installer](https://github.com/ViGEm/ViGEmBus/releases/latest).  

# Usage notes
Unlike say, vJoy, where the virtual device(s) are always present and UCR just grabs control of them, with ViGEm, the device(s) are created as required. ViGEm "Plugs in" a new device when you activate a profile with ViGEm as an output.

# What is Supported
Emulation of Xb360 and DS4 controller(s).

# What is Not Supported
**WARNING** Multiple controllers are currently not properly supported in ViGEm - strange things may happen if you try to emulate multiple xbox controllers.  