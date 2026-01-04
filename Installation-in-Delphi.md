To build and install VirtualTouchKeyboard4Delphi in Delphi XE2, XE3, XE4, XE6, XE7, XE8, 10, 11, 12 or 13 you need to follow these steps :

* Download the latest version of VirtualTouchKeyboard4Delphi from [GitHub](https://github.com/salvadordf/VirtualTouchKeyboard4Delphi).
* Decompress VirtualTouchKeyboard4Delphi into a directory and make sure your user has write privileges in that directory.
* Run Delphi.
* Open the file _packages\VirtualTouchKeyboard4Delphi.dproj_.
* Select the _Projects→Build all projects_ menu option. 
* When the build process ends select the Install context menu option in VirtualTouchKeyboard4Delphi.bpl.

To compile and install VirtualTouchKeyboard4Delphi in Delphi 7, 8, 2005, 2006, 2007, 2009, 2010 or XE you need to follow these steps :

* Download the latest version of VirtualTouchKeyboard4Delphi from [GitHub](https://github.com/salvadordf/VirtualTouchKeyboard4Delphi).
* Decompress VirtualTouchKeyboard4Delphi into a directory and make sure your user has write privileges in that directory.
* Run Delphi.
* Open the file _packages\VirtualTouchKeyboard4Delphi.dpk_ from Delphi which has VCL components.
* Click on the Compile button.
* Click on the Install button.

It's also recommended to add a new environment variable in Delphi called **VIRTUALTOUCHKEYBOARD4DELPHI** that points to the VirtualTouchKeyboard4Delphi directory. To create the environment variable you need to: 
* Select the _Tools→Options menu_.
* Click on _IDE→Environment Variables_.
* Click on the _New_ button.
* Type VIRTUALTOUCHKEYBOARD4DELPHI in the _variable name_ box.
* Click on the "..." button to select the VirtualTouchKeyboard4Delphi directory.
* Click the _OK_ button.

The demos use this environment variable in the search path.