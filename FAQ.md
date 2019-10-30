# Frequently Asked Questions

## Installation

### What platforms are supported?

RNAStructViz installs on Mac OSX 10.14, Ubuntu Linux, Linux Mint, and CentOS Linux.

### Can I install RNAStructViz on my Mac via brew? 

Yes!  If you are running OSX 10.14 and [Homebrew](https://brew.sh) is already installed, it should be as simple as:
```
$ brew install gtDMMB/core/RNAStructViz
```
See the [Mac OSX Install](https://github.com/gtDMMB/RNAStructViz/wiki/MaxOSXInstall) for more information.

### Can I install RNAStructViz from source?

Certainly; this is the default method on all non-Mac platforms.  See [Linux/Unix Source Install](https://github.com/gtDMMB/RNAStructViz/wiki/LinuxUnixInstallFromSource) for more information.

### But what if I don't have `sudo` privileges on my machine?

A local install from source should be possible; see the [specific instructions](https://github.com/gtDMMB/RNAStructViz/wiki/LocalSourceInstallNoSudo).

### Why are there no DEB binary packages to use with apt for Debian based Linux desktops like Ubuntu? 

Maintaining consistent binary packages that are both up-to-date with the most current software and tested to be bug-free on all possible platform use cases is a difficult task. We have made the decision not to support automated binary packages on Linux -- even though there is a Mac OSX equivalent installer that we do maintain. 
We have decided to use the most common ``brew`` command packaging of RNAStructViz to save average-case users a lot of installation troubles and woes which we worked out for you in the development cycle. The Mac OSX platform now has Apple-supported system deficiencies that make it suboptimal for developing and compiling new open source software from its source. If you are handy enough with your terminal on a Linux box that you can run Debian-based desktop environments, we assume that you will have no problems with following our detailed installation instructions for compiling RNAStructViz from source on your platform of choice.  

### What about Windows?  

We are unable to provide Windows-specific support at this time, but it just might be possible to install from source.  If you succeed, please [let us know](https://github.com/gtDMMB/RNAStructViz/issues).  

### I'm suddenly getting unusual library errors or compiler messages building from source. How do I fix this?

If you have successfully installed RNAStructViz before and are suddenly getting strange errors, it's time to upgrade your system libraries and versions of our software to the latest versions. 

On Mac OSX with Homebrew, this can be accomplished by running
```
$ brew update
$ brew reinstall gtDMMB/core/rnastructviz
```
For installations of the software which are compiled from source without an automated package, upgrading to the latest release will require recompiling RNAStructViz [from source](https://github.com/gtDMMB/RNAStructViz/wiki/LinuxUnixInstallFromSource):
```
$ git pull origin master
$ make clean && make
```
You may also consider upgrading to the most recent stable versions of the ``libcairo`` and ``fltk`` libraries before recompiling a new version of RNAStructViz. Recent releases of Apple's OSX have been seen to generate software crashes due to conflicts with OS internals and the cycle of ever evolving open source libraries. We provide a development package for FLTK 1.4.x which is not currently included in the official Homebrew sources on Mac to patch known graphics breakage since Mojave.

### Why do the Linux from-source install instructions require building FLTK from scratch instead of using a package manager like apt-get to put these libraries on the system? 

This is a semi-complicated question that has shown up in our user tests. When we were first developing the Linux compatible branches of the historical RNAStructViz source, our tests showed that the FLTK packages available with ``apt`` were broken in one form or another. We also require a non-standard compile option that goes into the FLTK build process to enable core ``libcairo`` support, which we make extensive use of with our graphics processing routines. There is technically an ``apt`` package to install FLTK with ``libcairo`` support enabled, though in our testing it was an unreliable mechanism to get this core functionality enabled on the system.  

The bottom line rule to follow if you encounter from-source installation problems, is that our WIKI pages have default instructions for a reason. If we suggest building FLTK (etc.) from source to be compatible with our usage of that library, there was probably an exceedingly good reason for documenting how to do so in our preliminary testing! Your mileage with a package manager like ``apt`` may vary.

### Are there sample RNA secondary structures available for me to explore with this application the first time I run it? 

Please see the [first run instructions](https://github.com/gtDMMB/RNAStructViz/wiki/FirstRunInstructions) page for how we recommend new users configure their fresh installs of RNAStructViz. Yes, there are in fact many sources of RNA structure files which are supported by the viewers built into RNAStructViz. Our default installation ships with a directory containing approximately 60-70 sample CT and Dot-Bracket (DOT) files for new users which have been sampled from multiple sources. These files can be viewed with the source code at [this link](https://github.com/gtDMMB/RNAStructViz/tree/master/sample_structures). Other standardized sources such as the [NCBI databases](https://www.ncbi.nlm.nih.gov/) contain sample RNA structures in the input formats we support in RNAStructViz.



## Core features FAQ

### What input formats are supported? 

We support the standard RNA secondary structure formats: [CT file data](https://rna.urmc.rochester.edu/Text/File_Formats.html#CT) and [DOT (Dot-Bracket)](https://rna.urmc.rochester.edu/Text/File_Formats.html#DotBracket) input sources. RNAStructViz also accepts a semi-standard text file format specified with [helix triples](https://github.com/gtDMMB/RNAStructViz/wiki/HelixTripleFileFormat). This helix triple file format is modeled after the output formats of a few of the more widely used sampling software utilities used to generate RNA secondary structure data. Unfortunately, vanilla [FASTA files](https://rna.urmc.rochester.edu/Text/File_Formats.html#FASTA) do not contain the pairing data we require for RNAStructViz. Historically, RNAStructViz has supported [BPSEQ files](http://www.rna.icmb.utexas.edu/), though this functionality has not been recently tested by our developers.

### Can I load multiple structures at once? 

Yes, but each structure must be contained in a separate input file. Users can load multiple files at once using SHIFT or CTRL key presses. The bulk of input files are then loaded into the RNAStructViz GUI for viewing where they are grouped into folders by the basic strand, or nucleotide base data associated with each sample. Users can visualize the differences in the secondary structures between these distinct samples of each class using the [arc diagram viewer](https://github.com/gtDMMB/RNAStructViz/wiki/ArcDiagrams). Predictive statistics on a group of samples used to compare the structural properties of the RNA samples are computed with the [statistics window](https://github.com/gtDMMB/RNAStructViz/wiki/StatsWindow) in the application. 

### Why doesn't feature 'XYZ' work as expected? 

Check the [known limitations](https://github.com/gtDMMB/RNAStructViz/wiki/KnownLimitations) page first to see if this is documented. If your concern is not already in the process of being resolved by our developers, please [post a new issue](https://github.com/gtDMMB/RNAStructViz/wiki/BugReportingAndErrors) to document your problems. Users are also welcom to contact us at [gtdmmb@gatech.edu](mailto:gtdmmb@gatech.edu) to communicate issues with their experiences running RNAStructViz, or to request new features in the software.

### Why does the zoom box in the diagram window disappear when I refocus the window? 

The zoom box will disappear when the program thinks you are trying to select a new zoom box. To prevent this from happening, refocus the window by clicking on the window title.