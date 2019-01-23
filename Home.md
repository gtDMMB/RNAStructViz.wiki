# The RNAStructViz RNA structure comparison tool WIKI and user documentation. Welcome back! 

<a href="https://github.com/gtDMMB/RNAStructViz/wiki/Screenshots"><img src="https://user-images.githubusercontent.com/22165688/51617301-f5245600-1ef9-11e9-8bae-379666dcb079.png" alt="More RNAStructViz Live User Action Shots!" /></a>

## Installation quick links

RNAStructViz can be installed from-source on Mac/Linux/Unix systems of all varieties provided you have *sane* prerequisite installations of the short list of existing software libraries we require (e.g., cairo and a modern version of FLTK). The most recent officially "stable" source release of our software is archived [here](https://github.com/gtDMMB/RNAStructViz/releases/latest). Mac users also have the convenient option of installing our custom made Brew packages, which includes a [gtDMMB-sponsored tap](https://github.com/gtDMMB/homebrew-core/blob/master/Formula/fltkwithcairo.rb) of the current (now working) 1.4.x FLTK GUI library which the most recent wave of Mojave users will require to get the otherwise hard-to-install library functionally up and running on their system. The following provides a quick list of our available install procedures on common supported platforms:

* Mac OSX Homebrew installer instructions are found [here](https://github.com/gtDMMB/RNAStructViz/wiki/MaxOSXInstall#default-using-brew)
* Linux / (BSD)Unix platform instructions for from-source installs are found [here](https://github.com/gtDMMB/RNAStructViz/wiki/LinuxUnixInstallFromSource) 
* Specific Mac OSX from-source installation instructions are found [here](https://github.com/gtDMMB/RNAStructViz/wiki/MaxOSXInstall#from-source)
* Caveats for the unsupported Windows 10 platform users are explained [here](https://github.com/gtDMMB/RNAStructViz/wiki/WindowsUsers)

## Comprehensive introduction to RNAStructViz

### Overview

This is the metaphorical "horse's mouth" with respect to user documentation for the features in the [RNAStructViz](https://github.com/gtDMMB/RNAStructViz) RNA structure viewer and graphical comparison tool. We are affiliated with and supported by the [gtDMMB](https://github.com/gtDMMB) (*Georgia Tech research group in Discrete Math and Molecular Biolog*) with which comes the support of GA Tech mathematics professor Christine Heitsch's notable recent grants and new funding sources. The software application has it's historical origin beginning in approximately 2012 with the coding efforts by [Chris Mize](https://github.com/themize) (now of *Google* software engineering fame). More recently through funding available at Georgia Tech, we have made a number of improvements to the historical source for the project and added a new (relatively) feature-rich UI into the mix which older users are now free to appreciate and re-install. The application primarily serves as a graphical comparison tool for CT-file-based structure samples on the same organisms, but also has a feature set which includes a color-coded [CT file](https://rna.urmc.rochester.edu/Text/File_Formats.html#CT) viewer and graphically based comparative statistics package built into the stock GUI. 

### Recent improvements

Our philosophy on open source software development as a group is to produce quality software projects with unique applications at the intersection of discrete math and biology. RNAStructViz is no exception to our list of source-based offerings on GitHub (see the [gtDMMB organization homepage](https://github.com/gtDMMB)). Key benefits underlying the use of our program for structure comparisons and graphical visualizations include the points outlined in our upcoming (draft pending) [application note](https://github.com/gtDMMB/RNAStructViz/wiki/ApplicationNotes). 
Additionally, recent funding of graduate student work at GA Tech by Christine Heitsch's group have allowed us to significantly improve the historical feature set boasted by RNAStructViz. 

Through the recent work of [Maxie D. Schmidt](https://github.com/maxieds) and [Anna E. Kirkpatrick](https://github.com/annakirkpatrick) in particular over 2018-2019, we have been able to substantially modernize the formerly stock code base for the application and provide a working source for the program which easily compiles (installs) on most modern Unix-based operating systems. Improvements to the application in this direction include better graphics rendering support, customizable user themes and artwork, configuration file based memory of user preferences, a *&lt;CTRL&gt;+A* keyboard shortcut option to select from a massive directory of prospective CT files, and a few readability improvements for would-be "hackers" of our source code.  

### Getting more support

Users seeking information on filing so-called [bug reports](https://github.com/gtDMMB/RNAStructViz/wiki/BugReporting) about unintentionally "bad" behavior in our software, users with additional installation or other support needs, and those with requests for new features to add to RNAStructViz over time should visit and consider posting to the list of [issues threads](https://github.com/gtDMMB/RNAStructViz/issues) which we track for the project. The developers and our [gtDMMB group](https://github.com/gtDMMB) as a whole will try to keep up with the requests users submit and archive here. Any requests for missing, or non-self-explanatory documentation, associated with our current WIKI site should also be posted as a new issue in this forum or reported by contacting one of the core developers listed in the footer information on this page. 

## Core executive features overview

We provide the following links to documentation on the **core** features and functionality of this application: 

1. [**RNA structure pairing vizualization documentation**](https://github.com/gtDMMB/RNAStructViz/wiki/GraphicalArcViz). Our updated software base includes newer [libcairo-based](https://www.cairographics.org/) graphics rendering and a use of transparency to add palatable depth to over and underlying structural details of the CT file representations being viewed by the users. This is the primary functionality of note in our application. We are certainly not the first to suggest this arc-by-arc layout for structural comparsions, but we *are* the first widely available open source software project to implement this type of vizualization for users and the curious biologist to keep handy in their toolbox :candy:. See [this image]() for a live action screenshot of this core RNAStructViz component.  
2. [**Live-action structural comparison statistics and graph data**](https://github.com/gtDMMB/RNAStructViz/wiki/StatsWindowDocs). Due to the work of one of our key undergraduate researchers in the group many years at GA Tech, we have built-in standard statistical plots and comparisons available to users of the application. See [this image]() and [here]() for examples demonstrating user capabilities of this feature in our software. 
3. [**Standard issue built-in (color-coded) CT file viewer capabilities**](https://github.com/gtDMMB/RNAStructViz/wiki/CTFileViewerDocs). There is many another application available for plaintext viewing and immediate comparison of the text-based [CT file format](https://rna.urmc.rochester.edu/Text/File_Formats.html#CT). However, being a comprehensive tool in that way, we also provide a quick and easy-to-use viewer built into our application. 
4. [**Documentation for user customization options and UI themes**](https://github.com/gtDMMB/RNAStructViz/wiki/UserThemesAndPreferences). We have recently made intentional efforts to improve the look and feel aspects of the user interface aspect of RNAStructViz. This documentation describes how to fine tune these new options while using the program. Note that users with special accessibility needs (in particular, for those with distinctive color contrast needs for visualization) can tweak much of the theming aspects of the GUI front-end to our application including adding specially contrasting (or non-contrasting) default color choices to display the UI. 

## Active publications and collaborator credits

Additionally, as a professionally funded academic reasearch group, we are of course also interested in disseminating information about our new work in peer-reviewed outlets. This application in particular is the subject of an [application note](https://github.com/gtDMMB/RNAStructViz/wiki/ApplicationNotes) (*draft currently under active revision*) which we will have submitted to [*Bioinformatics*](https://academic.oup.com/bioinformatics/) in the spring of 2019. Full credits for the software including a list of all historically active contributors to the source code and grant funds which have recently allowed us to expand support for the application are available [here](https://github.com/gtDMMB/RNAStructViz/wiki/Credits). 



