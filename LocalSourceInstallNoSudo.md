# Performing a local from-source install without sudo

For those users without ``sudo`` access on their target desktop environment, we provide the next instructions for compiling the dependencies of RNAStructViz starting from source in the user's home directory. The counterpart to this guide [found here](https://github.com/gtDMMB/RNAStructViz/wiki/LinuxUnixInstallFromSource) is intended for Linux and Unix users with access to the ``sudo`` command or with the ability to install system packages. We will minimally require Cairo, FLTK and the ViennaRNA (RNAlib) libraries to be available in the user's home directory to compile RNAStructViz from source. 

## Configuring pkg-config locally

## A local install of Cairo

## A local install of FLTK

The stock binary install of modern FLTK versions will in all likelihood not have Cairo 
support enabled by default. We require for parts of the windowing and enhanced drawing 
routines used in this branch of RNAStructViz. 
We assume that you will have Mesa / GL, Cairo (see above), etc. along with other dependencies needed on your system to 
build the FLTK windowing library (*with-cairo support*) on your local system. If this is already the 
case, the you will not need ``sudo``, or superuser, privileges to install RNAStructViz from source.
If for some reason these dependencies are not met on your Linux system, then we recommend that you 
contact your system administrator to install these necessary packages for you before proceeding to the 
next step. You can verify that the appropriate libraries are installed by running the following commands:
```
$ pkg-config glu --cflags --libs
-I/usr/include/libdrm -lGLU -lGL
$ pkg-config cairo --cflags --libs
-I/usr/include/cairo -I/usr/include/glib-2.0 -I/usr/lib/x86_64-linux-gnu/glib-2.0/include -I/usr/include/pixman-1 -I/usr/include/freetype2 -I/usr/include/libpng16 -I/usr/include/freetype2 -I/usr/include/libpng16 -lcairo
$ glxinfo | grep "OpenGL version"
OpenGL version string: 3.0 Mesa 18.0.5
```
Note that the output of these commands does not need to exactly match what appears above. The sample 
output from the previous commands is intended to give the user a good sense if you're on the right track. 

### Installing FLTK from source

Note that Mac OSX users attempting this local install method should opt for a recent release of the development branch of the FLTK 1.4.x library. The instructions vary somewhat on Apple-based platforms, so on Mac we highly suggest that new users install the [FLTKWithCairo formula](https://github.com/gtDMMB/homebrew-core/blob/master/Formula/fltkwithcairo.rb) using Homebrew to have their FLTK dependencies met (see the [Mac install notes](https://github.com/gtDMMB/RNAStructViz/wiki/MaxOSXInstall)).
First, we fetch and extract a recent stable version of the FLTK library source (v1.3.x) and extract it 
to our local home directory:
```
$ cd ~
$ wget http://fltk.org/pub/fltk/1.3.4/fltk-1.3.4-2-source.tar.bz2 
$ if [[ "$(echo $(sha256sum < fltk-1.3.4-2-source.tar.bz2) | sed -e 's/[[:blank:]-]*$//')" == "8cfe7690d70f9a3db5cd88748a82aa7958a9dc7ec3d7e94eef9063e107864150" ]]; then echo "SHA256 SUM OK"; else echo "SHA256 SUM IS MALFORMED ... ABORT!"; fi
$ tar xvjf fltk-1.3.4-2-source.tar.bz2
$ cd fltk-1.3.4-2
```
Now we need to enable the configure-time options which will enable Cairo support by default in 
our FLTK build: 
```
$ ./configure --enable-cairo --enable-threads
$ make 
```
That's almost it! 

### Setting export variables

Next, to tell the RNAStructViz *Makefile* where to find your local install of FLTK, we need to 
export the following variable:
```
$ export FLTKCONFIG=$(readlink -f ./bin)
$ export FLTK_INSTALL_DIR=$(readlink -f ./)
```
Finally, continue on to the building ``RNAStructViz`` from source step 
[below](https://github.com/gtDMMB/RNAStructViz/wiki/LinuxUnixInstallFromSource/_edit#completing-the-from-source-install).

## A local install of ViennaRNA




