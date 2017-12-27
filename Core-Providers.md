# Warning
Please note that for the initial releases, the setup process for some providers may involve getting a bit technical (Use of command-line etc).  
Many providers will require admin rights to set up due to installation of drivers etc.  

# Core Providers by functionality
| I/O Type | Input | Output | Provider Name |
|:---      |  :--: |  :---: | :---          |
| Keyboard / Mouse | * | * | [Interception](Core_Interception) |
| DirectInput (Non-Xbox) Joysticks / Pads | * | | [SharpDX_DirectInput](SharpDX_DirectInput) |
| DirectInput (Non-Xbox) Joysticks / Pads | | * | [vJoyInterfaceWrap](Core_vJoyInterfaceWrap) |
| Xbox pads | * | | [SharpDX_XInput](SharpDX_XInput) |
| Xbox pads / PS pads | | * | [ViGEm](Core_ViGEm) |
| Tobii Eye Tracker | * | | [Tobii_Interaction](Core_Tobii_Interaction) |
| Titan One | * | * | [TitanOne](Core_TitanOne) |

(Input = Read from physical device, Output = Send fake input)