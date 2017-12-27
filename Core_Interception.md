# About
The Interception provider enables keyboard and mouse input and output using the [Interception](http://www.oblita.com/interception) driver by Francisco Lopez.  
It supports multiple keyboards and mice, and is very "low level", so will fool more things into thinking faked input really is coming from one of your devices. 

# Installation Requirements
Admin rights  
Command-line usage  
Reboot required

# Installation Procedure
1. Download the latest `interception.zip` from the [Interception Releases Page](https://github.com/oblitum/Interception/releases)
2. Unzip this to a folder of your choice  
3. Open a command prompt as admin
4. In the command prompt, navigate to the folder you created in step 2, then to the `command line installer` folder
5. Type `install-interception.exe /install` and hit ENTER.
6. You should see `Interception successfully installed. You must reboot for it to take effect.`
7. Reboot

# What is Supported
Read input from any connected keyboard / mouse  
Send input as if it came from any connected keyboard / mouse  
Keyboard keys, mouse buttons, mouse delta movement, mouse wheel.

# What is Not Supported  
Whilst Interception does support "blocking" (Stopping things from seeing your input), this is so low level that it even intercepts CTRL-ALT-DEL, so we need to put some thought into how to enable this in UCR without making it too easy for the user to lock themselves out of their PC.  
As such, blocking is not currently supported in UCR
