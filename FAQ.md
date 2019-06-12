# Frequently Asked Questions

## Installation FAQ

### How do I install RNAStructViz? 

Mac OSX users have the option of installing RNAStructViz via a [Homebrew formula](https://github.com/gtDMMB/RNAStructViz/wiki/MaxOSXInstall). All other users on supported platforms, including Linux and modern Unix systems, should [install from source](https://github.com/gtDMMB/RNAStructViz/wiki/LinuxUnixInstallFromSource). 

### What do I do the first time I run RNAStructViz?

Please see the [first run instructions](https://github.com/gtDMMB/RNAStructViz/wiki/FirstRunInstructions) page. 

### Are installs of RNAStructViz supported on Windows? 

No. Unfortunately none of our developers work on the Windows platform, and FLTK, our windowing toolkit, is still difficult to install on Windows. If you do manage to get a [from-source install]() working on Windows, please email us at [gtdmmb@gatech.edu](mailto:gtdmmb@gatech.edu), or [post a new issue](https://github.com/gtDMMB/RNAStructViz/wiki/BugReportingAndErrors) to document the procedure for other users. 

## Core features FAQ

### What input formats for RNA secondary structures does RNAStructViz support? 

We support [CT files](https://rna.urmc.rochester.edu/Text/File_Formats.html#CT), [DOT (Dot Bracket) files](https://rna.urmc.rochester.edu/Text/File_Formats.html#DotBracket) and a custom hybrid [Helix Triple Format](https://github.com/gtDMMB/RNAStructViz/wiki/HelixTripleFileFormat) which is similar to the output format of many sampling programs. These are the two most standard text-only, non-proprietary file formats which encode enough information for us to operate on. Unfortunately, the [FASTA file format](https://rna.urmc.rochester.edu/Text/File_Formats.html#FASTA) does not contain the base pairing data we need for *RNAStructViz*. 

### Why is feature 'XYZ' limited when I try to use it? 

Check the [known limitations](https://github.com/gtDMMB/RNAStructViz/wiki/KnownLimitations) page first to see if this is documented. Otherwise consider asking the developers a question by sending email to [gtdmmb@gatech.edu](mailto:gtdmmb@gatech.edu), or [posting a new issue](https://github.com/gtDMMB/RNAStructViz/wiki/BugReportingAndErrors). 

## Miscellaneous questions FAQ

### Why does the zoom box in the diagram window disappear when I refocus the window? 

The zoom box will disappear when the program thinks you are trying to select a new zoom box. To prevent this from happening, refocus the window by clicking on the window title.

### Where do I find CT file samples to use with RNAStructViz? 

*RNAStructViz* ships with a sample set of CT-file-based structures for testing. See the [first run instructions](https://github.com/gtDMMB/RNAStructViz/wiki/FirstRunInstructions) to find instructions for copying these files to a local user home directory. There are also many public online research databases which provide samples of many sequenced micro-organisms and other specimens. For example, users can search the [NCBI databases](https://www.ncbi.nlm.nih.gov/guide/dna-rna/) and the [Comparitive RNA Project](http://www.rna.ccbb.utexas.edu/).