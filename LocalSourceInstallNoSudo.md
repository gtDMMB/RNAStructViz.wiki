# Local source install without sudo

For those users without ``sudo`` access on their target desktop environment, we provide the next instructions for compiling the dependencies of RNAStructViz starting from source in the user's home directory. The counterpart to this guide [found here](https://github.com/gtDMMB/RNAStructViz/wiki/LinuxUnixInstallFromSource) is intended for Linux and Unix users with access to the ``sudo`` command or with the ability to install system packages. 

We will minimally require Cairo, FLTK and the ViennaRNA (RNAlib) libraries to be available in the user's home directory to compile RNAStructViz from source. Note that we also assume that you are able to locally install the [OpenSSL](https://github.com/openssl/openssl) (for string hashing) and [Boost libraries](https://www.boost.org/doc/libs/1_71_0/libs/filesystem/doc/index.htm) (for portable C++ filesystem operations). The next local install instructions cover the difficult use cases where specialized instructions are needed to install the libraries without ``sudo``. Please [post a new issue](https://github.com/gtDMMB/RNAStructViz/wiki/BugReportingAndErrors) for support if your local use case requires documentation of the install instructions for these libraries.

## A local install of Cairo

Download the libcairo source and build it from scratch using the following commands (this can take a while):
```
$ cd ~
$ wget https://cairographics.org/releases/cairo-1.16.0.tar.xz
$ tar xf cairo-1.16.0.tar.xz
$ cd cairo-1.16.0
$ ./configure --prefix=`readlink .`
$ make
```

## A local install of FLTK

The stock binary install of modern FLTK versions will in all likelihood not have Cairo 
support enabled by default.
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

### Setting export variables

Next, to tell the RNAStructViz *Makefile* where to find your local install of FLTK, we need to 
export the following variable:
```
$ export FLTKCONFIG=$(readlink -f ./bin)
$ export FLTK_INSTALL_DIR=$(readlink -f ./)
```

## A local install of ViennaRNA

Run the following commands to download and build ViennaRNA locally:
```
$ cd ~
$ wget https://www.tbi.univie.ac.at/RNA/download/sourcecode/2_4_x/ViennaRNA-2.4.13.tar.gz
$ tar xvzf ViennaRNA-2.4.13.tar.gz
$ cd ViennaRNA-2.4.13
$ ./configure --disable-debug --disable-dependency-tracking --prefix=`readlink .`
$ make
```

## Configuring pkg-config locally

We previously set the export variables ``FLTKCONFIG`` and ``FLTK_INSTALL_DIR``. The way FLTK specifies the paths for its libraries and include files to be used as dependencies by other software is a pathological case. Luckily, both Cairo and Vienna (RNAlib) use the more standard ``pkg-config`` to accomplish the same task. This means that we do not need special cases to handle custom locations for the configuration files of these two libraries in the RNAStructViz *Makefile*. We do need to append the relevant entries to the ``PKG_CONFIG_PATH`` environment variable so that ``pkg-config`` can provide the correct local locations for the compile and link time paths in the *Makefile*. The following commands show the locations of these files in our home directory installations of the libraries:
```
$ ls -l ~/ViennaRNA-2.4.13/RNAlib2.pc
$ ls -l ~/cairo-1.16.0/src/cairo.pc
```
Now we need only set the ``PKG_CONFIG_PATH`` variable to include these paths:
```
$ export PKG_CONFIG_PATH="`readlink ~/cairo-1.16.0/src`:`readlink ~/ViennaRNA-2.4.13`:$PKG_CONFIG_PATH"
```
Finally, continue on to the building RNAStructViz from source step from the 
[sudoers install guide](https://github.com/gtDMMB/RNAStructViz/wiki/LinuxUnixInstallFromSource#completing-the-from-source-install).