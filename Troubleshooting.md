This page contains known problems when working with UCR and possible solutions.



**My profile does not activate successfully**

This is usually caused by missing installation of providers. Make sure that the used input/output devices' providers are installed correctly. See [Installation and Setup](Installation-and-Setup).



**I moved `context.xml` to the UCR folder**

Moving the `context.xml` configuration between versions of UCR is not supported and it might now be invalid for the new version. Please remove/move the `context.xml` and recreate your profile in the new version.