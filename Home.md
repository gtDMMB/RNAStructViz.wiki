# Welcome to the RNAStructViz WIKI 

<img src="https://user-images.githubusercontent.com/22165688/53954914-92e87480-40a5-11e9-8231-5b5cbc4e2fd1.png" alt="More RNAStructViz Live User Action Shots!" width="575" />

## Installation quick links

RNAStructViz can be installed from-source on Mac/Linux/Unix systems of all varieties provided you provided you have a few prerequisites (primarily cairo and a modern version of FLTK). The most recent officially "stable" source release of our software is archived [here](https://github.com/gtDMMB/RNAStructViz/releases/latest). Mac users also have the convenient option of installing our custom made Brew packages, which includes a [gtDMMB-sponsored tap](https://github.com/gtDMMB/homebrew-core/blob/master/Formula/fltkwithcairo.rb) of the current (now working) 1.4.x FLTK GUI library which many Mojave users will require to get the otherwise hard-to-install library functionally up and running on their systems. The following provides a quick list of our available install procedures on common supported platforms:

* Mac OSX Homebrew installer instructions are found [here](https://github.com/gtDMMB/RNAStructViz/wiki/MaxOSXInstall#default-using-brew)
* Linux / (BSD)Unix platform instructions for from-source installs are found [here](https://github.com/gtDMMB/RNAStructViz/wiki/LinuxUnixInstallFromSource) 
* Specific Mac OSX from-source installation instructions are found [here](https://github.com/gtDMMB/RNAStructViz/wiki/MaxOSXInstall#from-source)
* Caveats for the unsupported Windows 10 platform users are explained [here](https://github.com/gtDMMB/RNAStructViz/wiki/ShortAddendumForWindowsUsers)

## Comprehensive introduction to RNAStructViz

This is the metaphorical "horse's mouth" with respect to user documentation for the features in the [RNAStructViz](https://github.com/gtDMMB/RNAStructViz) RNA structure viewer and graphical comparison tool. We are affiliated with and supported by the [gtDMMB](https://github.com/gtDMMB) (*Georgia Tech research group in Discrete Math and Molecular Biology*) led by Prof. Christine Heitsch. You can see the details of our funding sources [here](https://github.com/gtDMMB/RNAStructViz/wiki/Credits#funding-sources-supporting-the-development-of-this-software). The application is primarily a graphical comparison tool for RNA secondary structures, but also includes a color-coded [CT file](https://rna.urmc.rochester.edu/Text/File_Formats.html#CT) viewer and graphically-based comparative statistics.

More precisely, RNAStructViz is an open source GUI for viewing and visualizing RNA structures encoded in the [CT and FASTA](https://rna.urmc.rochester.edu/Text/File_Formats.html) file formats (see also [here](http://projects.binf.ku.dk/pgardner/bralibase/RNAformats.html) and [here](http://www.ibi.vu.nl/programs/k2nwww/static/data_formats.html) for more information on the CT file format). Examples of such files can be found in online databases including the [NCBI databases](https://www.ncbi.nlm.nih.gov/guide/dna-rna/), [here (example.ct)](https://software.broadinstitute.org/software/igv/sites/cancerinformatics.org.igv/files/example.ct), [here (RA7680.ct)](http://rna.urmc.rochester.edu/RNAstructureWeb/Examples/RA7680.ct), and in the following databases (FASTA formatted): [RefSeq](ftp://ftp.ncbi.nlm.nih.gov/refseq/release/), [BLAST](ftp://ftp.ncbi.nlm.nih.gov/blast/db/FASTA), [TraceDB](ftp://ftp.ncbi.nlm.nih.gov/pub/TraceDB), [UniGene](ftp://ftp.ncbi.nlm.nih.gov/repository/UniGene/), and [UniVec](ftp://ftp.ncbi.nlm.nih.gov/pub/UniVec/). There are also external programs for conversions between the DOT bracket and CT file formats: [ct2dot](https://rna.urmc.rochester.edu/Text/ct2dot.html) ([online interface](http://rna.urmc.rochester.edu/RNAstructureWeb/Servers/ct2dot/ct2dot.html)) and [dot2ct](https://rna.urmc.rochester.edu/Text/dot2ct.html) ([online interface](http://rna.urmc.rochester.edu/RNAstructureWeb/Servers/dot2ct/dot2ct.html)).   

## Core features overview

We provide the following links to documentation on the **core** features and functionality of this application: 

1. [**RNA secondary structure visualization**](https://github.com/gtDMMB/RNAStructViz/wiki/GraphicalArcViz). Generate arc diagrams comparing up to three secondary structures using color and transparency. Also includes an export tool allowing generated images to be saved to disk for later use. [Screenshot](https://user-images.githubusercontent.com/22165688/51638708-181c2d80-1f2d-11e9-8357-d227c4815993.png).
2. [**Statistics comparing multiple predicted structures**](https://github.com/gtDMMB/RNAStructViz/wiki/StatsWindowDocs). Given a reference structure, compare multiple predictions on the same sequence by calculating statistics including number of true positives, false positives, false negatives, sensitivity, selectivity, and positive values. Also generates ROC plots and allows exporting of computed statistics in plain text format.  [Screenshot 1](https://user-images.githubusercontent.com/22165688/51640371-4a2f8e80-1f31-11e9-904e-045a1ccd2a23.png) and [screenshot 2](https://user-images.githubusercontent.com/22165688/51640372-4a2f8e80-1f31-11e9-9dd6-ea59078491b3.png).
3. [**Full CT file viewer with highlighing**](https://github.com/gtDMMB/RNAStructViz/wiki/CTFileViewerDocs). View CT files, with color coding, without leaving RNAStructViz.
4. [**Limited radial layout viewer**](https://github.com/gtDMMB/RNAStructViz/wiki/RadialLayoutViewer). View a selected version of the radial layout for a structure.
5. [**Customization options and UI themes**](https://github.com/gtDMMB/RNAStructViz/wiki/UserThemesAndPreferences).Fine tune many aspects of the RNAStructViz user interface. Users withaccessibility needs (in particular, those with color contrast needs) can tweak most of the colors used in the application, including using especially contrasting (or non-contrasting) color choices in the UI.

## Getting more support

Bug reports, feature requests, and general support inquiries may be posted in the GitHub [issues threads](https://github.com/gtDMMB/RNAStructViz/issues) which we track for the project. The developers and our [gtDMMB group](https://github.com/gtDMMB) as a whole will try to keep up with the requests users submit and archive here. Any requests for missing, or confusing documentation, associated with our current WIKI site should also be posted as a new issue in this forum or reported by contacting one of the core developers listed in the footer information on this page. 



