# Installation #

Caveat emptor:
  * The interface does not yet support full hierarchical composition of parts, even though this is specified in the language and supported by the C++ backend.
  * The tool has some severe bugs in its data-handling. About 1/3 of the time it will say that it has failed to save your work. When this happens, exit the program and start it again. Sometimes your work was actually saved, and sometimes not. We deeply apologize for this bug, and will resolve it soon.

## Install the application ##

You will need to install the following items, in order:
  1. A Java runtime environment (JRE), such as the one [provided by java.com](http://www.java.com/en/download). It is very likely that you already have one installed on your system. java.com has a link to test your computer for Java. Note: from time to time Java is updated in such a way that older JREs cannot run code compiled by the latest version. If you encounter a version error when launching n2a, update your JRE.
  1. [n2a.jar](http://sourceforge.net/projects/n2a/files/n2a.jar/download). This is the only file you need. You can safely ignore everything else in the downloads area.

If you have a JRE installed, you should be able to directly launch the N2A jar. When time permits, we will embed a simple installer that copies the jar to a standard location on your system and adds appropriate links in your desktop environment. Even without these, you should always be able to launch directly from the jar.

## Install a simulator ##

Each simulator supported by N2A has an associated "backend" module that generates input files and starts/monitors the simulation. Currently we only support two simulators.

### C++ ###

This backend directly generates C code. It compiles and runs it as a self-contained program. All you need is g++, the GCC compiler for c++. If you are running on Mac or Linux, simply ensure that the compiler package is installed on your system (almost universally the case for Linux).

_If you are running on Windows_, follow these instructions to set up a MinGW compiler:
  * Download the [installer](http://sourceforge.net/projects/mingwbuilds/files/mingw-builds-install/mingw-builds-install.exe/download). This little utility helps you pick an appropriate version for your system.
  * When you run the installer, pick pthreads and SEH.
  * All the installer does is grab the right zip file. Expand it in your Program Files directory.
  * Add the directory where g++.exe resides to your system path.
    * The directory will be something like: <install dir>/mingw64/bin
    * You can change the system path in Control Panel : System and Security : System : Advanced tab : Environment Variables button.
    * Add it to PATH in your User variables, as it will be less cluttered, and editor is incredibly awkward on long strings.

We will eventually support cl (the Microsoft compiler/linker) as an alternative on Windows. However, we will continue to recommend the MinGW compiler because it is smaller and faster to install than Visual Studio or the Windows SDK.

### Xyce ###

Xyce is a parallel version of the well-known SPICE electrical circuit simulator. It was originally created to run massive electronic circuit simulations on supercomputers, though it is perfectly able to run on your laptop.

We have added some custom neural components at roughly the same level as transistors and other electronic parts.

To obtain it, go to the [Xyce website](http://xyce.sandia.gov/) and follow the instructions to request a copy.