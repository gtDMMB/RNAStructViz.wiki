# Installation procedure from source on Linux / BSD Unix variants

## Alternate installation on Linux using Homebrew

On Debian / Ubuntu you can install the package ``linuxbrew-wrapper`` to install the typical ``brew`` command 
on OSX (see official instructions [here](https://github.com/gtDMMB/RNAStructViz/wiki/MaxOSXInstall#default-using-standardized-homebrew-install-procedure-only)): 
```
$ sudo apt-get install linuxbrew-wrapper
$ brew install gtDMMB/core/RNAStructViz
```

## Debian-based Linux from source (requires sudo)

First install the Mesa/GL libs with apt if you do not already have them on your system:
```
$ sudo apt-get install libglu1-mesa-dev mesa-common-dev libxinerama-dev
```
If problems with the package names arise, you can try searching for the correct package to install by issuing the following command:
```
apt-cache search package-name
```
Once these libraries are installed make sure that you have the development packages for 
Cairo installed by running:
```
$ sudo apt-get install libcairo2-dev
```

### Installing FLTK 1.4.x from source

We fetch and extract a recent stable version of the FLTK library source (v1.3.x) and extract it 
to our local home directory:
```
$ cd ~
$ wget http://fltk.org/pub/fltk/1.3.4/fltk-1.3.4-2-source.tar.bz2 
$ if [[ "$(echo $(sha256sum < fltk-1.3.4-2-source.tar.bz2) | sed -e 's/[[:blank:]-]*$//')" == "8cfe7690d70f9a3db5cd88748a82aa7958a9dc7ec3d7e94eef9063e107864150" ]]; then echo "SHA256 SUM OK"; else echo "SHA256 SUM IS MALFORMED ... ABORT!"; fi
$ tar xjf fltk-1.3.4-2-source.tar.bz2
$ cd fltk-1.3.4-2
```
Now we need to enable the configure-time options which will enable Cairo support by default in 
our FLTK build: 
```
$ ./configure --enable-cairo --enable-threads
$ make
$ sudo make install 
```


You can verify that the install was successful by verifying that the following output is sane:
```
$ which fltk-config
/usr/local/bin/fltk-config
$ fltk-config --libs --use-cairo
```
Next, we tell the ``RNAStructViz`` *Makefile* where it should look for 
``fltk-config``:
```
$ export FLTKCONFIG=`which fltk-config`
```

### Installing Vienna RNA (RNAlib) from source

We will require the latest source of [Vienna RNA](https://www.tbi.univie.ac.at/RNA/) 
to install the necessary *RNAlib* library which 
we utilize to generate radial layout diagrams in the application:
```
$ sudo apt-get install python3-dev libmpfr6 python-dev
$ cd ~
$ wget https://www.tbi.univie.ac.at/RNA/download/sourcecode/2_4_x/ViennaRNA-2.4.11.tar.gz
$ echo "9913fc04a6f2ab380bd492301f9c5a07cfe1b6c9ca437261de03691c3d3d6837" > expectedSHA.diff
$ echo $(sha256sum < ViennaRNA-2.4.11.tar.gz | sed -e 's/\(^[[:alpha:][:digit:]]*\) .*/\1/') actualSHA.diff
$ diff expectedSHA.diff actualSHA.diff
$ rm *.diff
```
If the output of the ``diff`` command in the last listing checks out, then we can continue below by installing Vienna and its component library from source:
```
$ tar xvzf ViennaRNA-2.4.11.tar.gz
$ cd ViennaRNA-2.4.11
$ ./configure --disable-debug --disable-dependency-tracking --with-python
$ make
$ sudo make install
```
Test if the library is installed by running:
```
$ pkg-config --cflags --libs RNAlib2
-pthread -I/usr/local/include -I/usr/local/include/ViennaRNA -L/usr/local/lib -lRNA -fopenmp
```
### Completing the install from source

Now we need to build ``RNAStructViz`` from source using 
[these instructions](https://github.com/gtDMMB/RNAStructViz/tree/with-cairo#rnastructviz-from-source-install-instructions).

## Generic Linux from source (local FLTK library build)

The stock binary install of modern FLTK versions will in all likelihood not have Cairo 
support enabled by default. We require for parts of the windowing and enhanced drawing 
routines used in this branch of ``RNAStructViz``. 
We assume that you will have *GL*, *Cairo*, etc. along with other dependencies needed on your system to 
build the FLTK windowing library (*with-cairo support*) on your local system. If this is already the 
case, the you will not need ``sudo``, or superuser, privileges to install ``RNAStructViz`` from source.
If for some reason these dependencies are not met on your Linux system, then we recommend that you 
contact your system administrator to install these necessary packages for you before proceeding to the 
next step. You can verify that the appropriate libraries are installed by running the following:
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

Next, to tell the ``RNAStructViz`` *Makefile* where to find your local install of FLTK, we need to 
export the following variable:
```
$ export FLTKCONFIG=$(readlink -f ./bin)
$ export FLTK_INSTALL_DIR=$(readlink -f ./)
```
Finally, continue on to the building ``RNAStructViz`` from source step 
[below](https://github.com/gtDMMB/RNAStructViz/wiki/LinuxUnixInstallFromSource/_edit#completing-the-from-source-install).

## Completing the from-source install

Now on to building RNAStructViz from source.
We need to fetch a local copy of the RNAStructViz source code (using the new ``with-cairo`` 
branch) so that we can build it for ourselves:
```
$ cd ~
$ git clone git@github.com:gtDMMB/RNAStructViz.git
$ cd RNAStructViz
```
Alternately, without the need for the public-key-based checkout, run: 
```
$ cd ~
$ git clone https://github.com/gtDMMB/RNAStructViz.git
$ cd RNAStructViz
```
Now we must switch to the current *with-cairo* branch source: 
```
$ git checkout with-cairo
```
Now we are ready to build the source: 
```
$ make clean && make && make run
```
At this point if all goes well you should have a working copy of the RNAStructViz binary in the src/ directory. Let's make an alias for this command so it's easier to find and use on the system:
```
$ echo "alias RNAStructViz=\'$(readlink -f src/RNAStructViz)'" >> ~/.bashrc
$ source ~/.bashrc
$ RNAStructViz
```
Alternately, if you want your recent build of ``RNAStructViz`` innstalled in your default 
system search path, you can choose to just install the application globally on 
your system by running the following command:
```
$ sudo make install
```
Enjoy the application -- and don't forget to stop by the 
[WIKI site](https://github.com/gtDMMB/RNAStructViz/wiki) for more 
user documentation!