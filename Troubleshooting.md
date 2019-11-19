This page contains known problems when working with UCR and possible solutions.



**I cannot bind my triggers on the controller**

The (analog) triggers on an Xbox controller or Dualshock controllers are analog which means you need to use plugins which use `Axis` as input to map them.



**My analog trigger does not let go when I release the button**

Analog triggers on the Xbox controller or Dualshock controllers does not rest in the middle of the axis at `0`. You should set your output from `-100` to `100` when using `Button to Axis`.



**How do I bind my Mouse to a Joystick?**

A mouse produces `Delta` values as input and you need to use the delta plugins. More information can be found in the `README`.



**My profile does not activate successfully**

This is usually caused by missing installation of providers. Make sure that the used input/output devices' providers are installed correctly. See [Installation and Setup](Installation-and-Setup).



**I moved `context.xml` to the UCR folder**

Moving the `context.xml` configuration between versions of UCR is not supported and it might now be invalid for the new version. Please remove/move the `context.xml` and recreate your profile in the new version.