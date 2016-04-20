Installing and building - all platforms
---------------------------------
Hector relies on several libraries, all of which are freely available
under a GPL or similar license. In order to build and run Hector, you
will need to download and install these libraries on your system. These include:

* *REQUIRED*: Boost. Free peer-reviewed portable C++ source libraries, available at http://www.boost.org/. 
~~Hector uses only the parts of Boost that are implemented as header libraries (i.e., all of the code is 
contained in header files that are included and compiled with the Hector source). Therefore, all you need to 
do to set up Boost is to download and extract it.~~ Hector now requires the `filesystem` and `system` Boost libraries, so this needs to be built; follow the setup instructions in the Boost documentation. Hector requires Boost version ≥ 1_52_0, and has been tested up to 1_60_0. **Recent Mac OS note**: in recent OS versions, Apple has changed to using the clang `libc++` standard library instead of the GNU `libstdc++` (although this is still available as an option). If you run into trouble, make sure that the Boost library is built against these too, e.g.: `./bootstrap.sh --with-libraries=filesystem toolset=clang cxxflags="-stdlib=libc++" linkflags="-stdlib=libc++"`

* *REQUIRED*: Gnu Scientific Library. A numerical library for C and C++, available at http://www.gnu.org/software/gsl/. You will need to download and follow the GSL README instructions. If you are running on Windows please see the Windows install guide below. For Linux and Mac, unpack the GSL tar file in the location of your choice. Follow the setup instructions in the GSL README file. Briefly, they comprise three steps:  `./configure`, `make`, and `make install`. You will need to have root (superuser) privilege to perform the last step, unless you choose an install directory somewhere under your own home directory (see the GSL README for instructions on how to do this).  Hector has been tested with GSL versions 1.16 - 2.1.

All instructions below assume that you've downloaded the [Hector zip file](https://github.com/JGCRI/hector/archive/master.zip) or [cloned](http://git-scm.com/docs/git-clone) the repository.

Installing and building - Mac OS X (Xcode)
---------------------------------

These directions assume a basic familiarity with Xcode and Mac OS X software installation. (If you're going to use `make` and not Xcode, see Linux directions below.)

* Install [Xcode](https://developer.apple.com/xcode/downloads/) if necessary. Hector has been built and tested with Mac OS 10.8.5 and 10.11 (El Capitan). The project files are for Xcode 6.3.
* Download and install Boost and GSL, following instructions above.
* From Xcode, open the project file in `project_files/Xcode/hector.cxodeproj`.
* Build the project. See below if you encounter errors.
* Change the current Scheme settings (Scheme->Edit Scheme) and add a command-line argument (*Arguments* tab, e.g. "input/hector_rcp45.ini"). Also set the working directory to the repository root.
* Run!

Xcode Build Settings to check/change if you encounter build errors:
* *Architectures-Base SDK*: OS X version on machine
* *Build Options-Compiler for C/C++/Objective-C*: Default compiler
* *Search Paths-Header Search Paths*: "/usr/local/include" [or other header directories]
* *Search Paths-Library Search Paths*: "/usr/local/lib/" [or other library directories]
* *LLVM-Language-C++-C++ Standard Library*: libc++ (LLVM C++ standard library with C++11 support)
* *Linking-Other Linker Flags*: "-lgsl -lgslcblas -lm -lboost_filesystem -lboost_system"

**IMPORTANT MAC (El Capitan) NOTE** - Mac OS will preferentially do dynamic linking, which we've seen cause problems. If you get an error like `dyld: Library not loaded: libboost_system.dylib` when you try to run, the system can't find the dynamic library at runtime. The simplest way I've found to deal with this is to go into the boost library folder and delete the `libboost_filesystem.dylib` and `libboost_system.dylib` files, and then re-build. This forces the linker to use the static versions of those libraries.

Installing and building - Windows
---------------------------------

**GNU Scientific Library (GSL)**

* Download CMake http://cmake.org/download/
* Clone (using Git) this repository: https://github.com/ampl/gsl to your machine. (Note errors may occur later, building with Visual Studio, if there are spaces in the full path to this directory.)
* Open the CMake GUI and select the source directory - the gsl source code you downloaded.
* Set the build directory to anywhere you like (I set mine to [same base path as gsl]/gsl-build).
* Click "Configure"
     * At this point CMake asks about which compiler to generate for. What worked best for us (Windows 8, VS 2015) was "Visual Studio 2014 (32 bit)".
     * CMake will also highlight configuration properties you may want to change. Click the GSL_install, do not click on the shared library.
* Click "Generate". CMake will now generate and save VS project files in the build directory you specified.
* Go to the build directory, open up the `DEBUG` folder, and double click on `ALL_BUILD.vcxproj`.  This should open up the GSL project in Visual Studio. Change the VS target to Debug, and build. Close VS and repeat this step in the `RELEASE` folder.
* At this point, there should be a `gsl` directory in the build directory which contains the GSL files you will want to include in hector. Under `Debug` and `Release` you will find the static `.lib` files as well.

**Boost Library**
* Download boost library (http://www.boost.org/doc/libs/1_60_0/more/getting_started/windows.html)
* open the VS developer command prompt by typing dev in the start search field.  (Make sure you are running with administrative privileges.)
* cd into the location of the boost library
* run bootstrap.bat
* run b2 --with-filesystem
* link \boost\stage\lib within the VS directories 
(to be completed)

**Visual Studio**

* Install Visual Studio, if necessary
     * VS 2105, at least, doesn't install C++ by default, so do a custom install.
* Currently the Hector repository includes a VS project file, but not the symbolic links to the model's `source` and `headers` directories you'll need to create in `project_files\VS2015\hector` (TODO: check this path). Create them using `mklink`.
* If creating a new project from scratch, make sure to (note some of these have to be set for each configuration, Debug and Release):
     * exclude `hector/source/input/examples`
     * not use precompiled headers
     * disable certain security warnings (see issue #117)
     * libraries as multi-threaded DLLs
     * pull symbol data from Microsoft symbol servers (cached)
     * set the working directory and command-line arguments correctly
* Under project properties, make sure the GSL and Boost directories are included in the header search path.
* Under project properties, make sure `gsl.lib` and `gslcblas.lib` are listed as additional inputs to the linker, and the linker search directory includes wherever you've put GSL.
* open hector/project_files/VS
    * double click hector.sln (this will open both the library files and hector files)
    * make sure to click on hector under Solution to change Hector properties

Installing and building - Linux
---------------------------------

The Hector makefiles look for the required libraries (above) in certain default
locations, but those defaults can be overridden by setting the
environment variables described below.

**Boost**

Environment variables:

* BOOSTROOT (default `$(HOME)/src/boost_$(BOOSTVERSION)`).
This variable should contain the full name of the directory created
when you unpacked Boost. If you unpacked Boost in `$(HOME)/src`, then
all you need to do is set the `BOOSTVERSION` variable (*q.v.* below) and leave this variable
at its default value. If you unpacked Boost somewhere else, or if you changed the name
of the directory that was created when you unpacked it, then you will
need to set this variable explicitly. 

* BOOSTVERSION (default: `1_52_0`). This variable should contain the
version number of the version of Boost that you installed.  The
version number will appear in the name of the tar file you
downloaded. The `BOOSTVERSION` variable is used in the default value of `BOOSTROOT` to determine the default installation
directory. If you override the default value of `BOOSTROOT` you can ignore this variable.

**GNU Scientific Library (GSL)**

The default
install location for GSL is /usr/local, and that is also the default for
Hector. Therefore, if you use the GSL default installation procedure,
you will not need to override the Hector defaults. If you choose to
install GSL somewhere else, use the environment variable below to indicate
where you installed it.

Environment variables:

* GSLROOT (default: `/usr/local`).
    Set this variable to the same install directory that you used when you
    configured GSL.

**Shared Library Search Path**

Some of the libraries used by Hector (such as the GSL) will be
compiled into shared libraries that will loaded at run time. It is
best if these libraries are in directories that are part of your
system's shared library search path. On many systems `/usr/local` is
already in that path. If you install the libraries somewhere else,
you may need to add the installation directories to the list given in
`/etc/ld.so.conf`. Whether or not you install the GSL libraries in the default location, when you compile and install them 
you may need to refresh the library cache by running
`ldconfig` (which generally requires root privilege), or by rebooting your system 
(which does not).

If you are unable to add your library installation directory to the
library search path, you will need to add the installation directory
to the environment variable `LD_LIBRARY_PATH`.  Try not to use this approach if you 
can help it because it can cause some conflicts with other software on your system.
Instead, ask your system administrator if ldconfig is right for you.

**Building Hector**

Once the necessary libraries are installed, change to the top-level
Hector directory and type `make hector`. The hector executable will
be built in the `source/` subdirectory. If you ever need to rebuild,
you can type `make clean` to clear away the executable and all of the
intermediate files.

There are two additional environment variables that you can use to
fine-tune the build process. The `CXXEXTRA` variable is passed to the
C++ compiler. You can use this variable to pass extra options to the
compiler without changing the Makefile. In particular, specifying
optimization options in `CXXEXTRA` such as -O or -O0 will override the
default value of -O3.

The `CXXPROF` variable is passed both to the compiler and the linker.
It is intended to turn on performance profiling, which must be
specified at both the compile and link stages of the build, so it
generally should be either unset (for normal operation) or set to -pg
(for profiling). Profiling slows the code down dramatically, so if you use it, be
sure to unset `CXXPROF`, clean the build directories with `make clean`, 
and rebuild when you are ready to go back to
production runs.

Installing and building - iOS/Android
---------------------------------
Not yet. ;)