This backend directly generates C++ code. It compiles and runs it as a self-contained program. All you need is g++, the GCC compiler for c++. If you are running on Mac or Linux, simply ensure that the compiler package is installed on your system (almost universally the case for Linux).

_If you are running on Windows_, follow these instructions to set up a MinGW compiler:
  * Download the [installer](http://sourceforge.net/projects/mingw-w64/files/Toolchains%20targetting%20Win32/Personal%20Builds/mingw-builds/installer/mingw-w64-install.exe/download). This little utility helps you pick an appropriate version for your system.
  * When you run the installer, pick pthreads and SEH.
  * All the installer does is grab the right zip file. Expand it in your Program Files directory.
  * Add the directory where g++.exe resides to your system path.
    * The directory will be something like: {install dir}/mingw64/bin
    * You can change the system path in Control Panel > System and Security > System > Advanced tab > Environment Variables button.
    * Add it to PATH in your User variables, as it will be less cluttered, and editor is incredibly awkward on long strings.

We will eventually support cl (the Microsoft compiler/linker) as an alternative on Windows. However, we will continue to recommend the MinGW compiler because it is smaller and faster to install than Visual Studio or the Windows SDK.