# Windows
## Dependencies
To compile from source you will need to first ensure [cmake](http://www.cmake.org/download/) is installed on your system. You will also need the [Direct X SDK](http://www.microsoft.com/en-us/download/details.aspx?id=6812)
### Visual Studio
If you have `cmake` installed, just clone the DarkCore repository and then run the DARKCORE_VS2013_SLN.bat

If you have a different version of Visual Studio, you may need to modify this a bit. Feel free to send in a pull request with changes you have made to support newer versions of Visual Studio.

The command that gets run is `cmake -G "Visual Studio 12" --build ..`

Next, open the "build" folder that cmake generated. Inside this folder you will find `DarkCore.sln`. Open it up and hit `Build\Build Solution` or `F7` in Visual Studio.

This will generate a `build\Debug\DarkCore.dll`.

That's it!