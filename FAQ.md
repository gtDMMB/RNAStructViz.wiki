# Frequently Asked Questions

## Installation FAQ

### What platforms are supported?

We support RNAStructViz installs on Mac OSX, Linux, and other modern Unix-like operating systems. Our support of the Mac platform is limited to the most recent 10.14 release of OSX. We have successfully tested the install process for RNAStructViz on Ubuntu Linux, Linux Mint and CentOS distributions. Given testing and hardware constraints, we are not currently able to test this software on Windows.

### How do I install RNAStructViz? 

We have developed a [Homebrew](https://brew.sh) formula on the gtDMMB organization website
hosted at [this link](https://github.com/gtDMMB/homebrew-core/tree/master/Formula) which allows users of recent Mac OSX releases to simplify the install process of RNAStructViz. Documentation for the ``brew`` install method on a Mac is found [here](https://github.com/gtDMMB/RNAStructViz/wiki/MaxOSXInstall). The default method of installation on all other supported platforms is to [compile from source](https://github.com/gtDMMB/RNAStructViz/wiki/LinuxUnixInstallFromSource). There are a number of considerations for how users should start with the from-source installations of RNAStructViz. The most important factor is whether you have local administrator privileges (i.e., access to the ``sudo`` command) on the machine you will be using to compile RNAStructViz. 

Standard packages from many Linux distributions and BSD Unix variants simplify the installation of dependencies needed to run this software. For those users in a ``sudo``-constrained environment, it is also possible to install the dependency libraries for RNAStructViz including ``libcairo`` and ``fltk`` locally without superuser rights and build the application locally using this setup. Our WIKI pages on the from-source build installation procedures document both methods.

### Are there sample RNA secondary structures available for me to explore with this application the first time I run it? 

Please see the [first run instructions](https://github.com/gtDMMB/RNAStructViz/wiki/FirstRunInstructions) page for how we recommend new users configure their fresh installs of RNAStructViz. Yes, there are in fact many sources of RNA structure files which are supported by the viewers built into RNAStructViz. Our default installation ships with a directory containing approximately 60-70 sample CT and Dot-Bracket (DOT) files for new users which have been sampled from multiple sources. These files can be viewed with the source code at [this link](https://github.com/gtDMMB/RNAStructViz/tree/master/sample_structures). Other standardized sources such as the [NCBI databases](https://www.ncbi.nlm.nih.gov/) contain sample RNA structures in the input formats we support in RNAStructViz.

### Do you support Windows?

Not specifically. None of our core developers are based on this platform, and FLTK (the lightweight windowing toolkit we use in the application) has a known difficult from-source install procedure on Windows. If you do, however, manage to perform a successful install of RNAStructViz on Windows, we would like to [hear about it](mailto:gtdmmb@gatech.edu) and pass on these install docs to other users of RNAStructViz.

## Core features FAQ

### What input formats are supported? 

We support the standard RNA secondary structure formats: [CT file data](https://rna.urmc.rochester.edu/Text/File_Formats.html#CT) and [DOT (Dot-Bracket)](https://rna.urmc.rochester.edu/Text/File_Formats.html#DotBracket) input sources. RNAStructViz also accepts a semi-standard text file format specified with helix triples as described in [this link](https://github.com/gtDMMB/RNAStructViz/wiki/HelixTripleFileFormat). This helix triple file format is modeled after the output formats of a few of the more widely used sampling software utilities used to generate RNA secondary structure data. Unfortunately, vanilla [FASTA files](https://rna.urmc.rochester.edu/Text/File_Formats.html#FASTA) do not contain the pairing data we require to generate out visualizations with RNAStructViz. Historically, RNAStructViz has supported [BPSEQ files](http://www.rna.icmb.utexas.edu/), though this functionality has not been recently tested by our developers.

### Can I load multiple structures at once? 

Yes, but each structure must be contained in a separate input file. Users can load multiple files at once using **[SHIFT]** or **[CTRL]** key presses. The bulk of input files are then loaded into the RNAStructViz GUI for viewing where they are grouped into folders by the basic strand, or nucleotide base data associated with each sample. Users can visualize the differences in the secondary structures between these distinct samples of each class using the [arc diagram viewer](https://github.com/gtDMMB/RNAStructViz/wiki/ArcDiagrams). Predictive statistics on a group of samples used to compare the structural properties of the RNA samples are computed with the integrated [statistics window](https://github.com/gtDMMB/RNAStructViz/wiki/StatsWindow) in the application. 

### Why doesn't feature 'XYZ' work as expected? 

Check the [known limitations](https://github.com/gtDMMB/RNAStructViz/wiki/KnownLimitations) page first to see if this is documented. If your concern is not already in the process of being resolved by our developers, please [post a new issue](https://github.com/gtDMMB/RNAStructViz/wiki/BugReportingAndErrors) to document your problems. Users are also welcom to contact us at [gtdmmb@gatech.edu](mailto:gtdmmb@gatech.edu) to communicate issues with their experiences running RNAStructViz, or to request new features in the software.

### Why does the zoom box in the diagram window disappear when I refocus the window? 

The zoom box will disappear when the program thinks you are trying to select a new zoom box. To prevent this from happening, refocus the window by clicking on the window title.