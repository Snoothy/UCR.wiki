# About
Enables emulation of DirectInput sticks using [Shaul's vJoy Driver](http://vjoystick.sourceforge.net/site/).  
Please note that whilst Shaul did add virtual Xbox support to later versions of vJoy, that this is not supported via this core UCR provider.  
Instead, the core UCR provider for Xbox emulation is [Core_ViGEm](Core_ViGEm)

# Installation Requirements
Admin Rights

# Installation Procedure
1. Download and run the latest installer from the [vJoy Download Page](http://vjoystick.sourceforge.net/site/index.php/download-a-install/download)

# Post-Install Configuration
Note that vJoy installs a couple of useful apps, notably the `Configure vJoy` utility which allows you to add and remove virtual sticks as well as change their capabilities (Number of buttons and axes etc).  
UCR is currently unable to configure vJoy, so you must do it manually using this utility.  

# What is Supported
Set state of all 8 axes, 128 buttons, 4 POVs for all 8 vJoy sticks.  

# What is Not Supported
Force Feedback