# Instructions for new users

## First-run welcome dialog display

To get users up and running with RNAStructViz, the first time the application runs, it displays a welcome 
dialog of the following form:

<img src="https://user-images.githubusercontent.com/22165688/68347840-2efbcd00-00c6-11ea-8b42-49baa7ca7528.png" width="650" />

This dialog can always be accessed again by clicking on the circled help (question mark) button at the top right of the left-hand-side main window pane. The dialog will display every time you start RNAStructViz until you turn off this behavior. Using this welcome dialog screen, you can easily copy the link to the [front page of this WIKI](https://github.com/gtDMMB/RNAStructViz/wiki) to your desktop clipboard. Users can also skip the [manual terminal instructions](https://github.com/gtDMMB/RNAStructViz/wiki/FirstRunInstructions/_edit#copy-sample-structures-to-your-home-directory-manually-with-a-terminal) for copying our set of sample structure files directly into your home directory by clicking a button. When users access the welcome dialog by clicking on the help button at the top of the application window, you will also be able to view a [quick-start tour](https://github.com/gtDMMB/RNAStructViz/wiki/FirstRunInstructions/_edit#a-tour-of-the-features-of-rnastructviz) of the features of RNAStructViz by clicking on one of the displayed buttons.

## Copy sample structures to your home directory (manually with a terminal)

The sample CT and DOT files shipped with RNAStructViz are available in ``${INSTALLATION-PREFIX-DIR}/RNAStructViz/sample_structures/`` ([browse the files online](https://github.com/gtDMMB/RNAStructViz/tree/master/sample_structures)). On Mac OSX (if you installed with our brew package), you can copy the structures into an easier to find location by running the following commands at your terminal:
```
$ cd ~
$ mkdir -p RNAStructViz
$ cp -R /usr/local/opt/rnastructviz/sample_structures ./RNAStructViz/
$ cd RNAStructViz/sample_structures
$ RNAStructViz
```
On Linux and other Unix systems (for users who ran ``sudo make install``), commands to copy the initial sample structures into a working directory inside of the user's home directory are as follows:
```
$ cd ~
$ cp -r /usr/local/share/RNAStructViz ./
$ cd RNAStructViz/sample_structures
$ RNAStructViz
```
For users with a local install of RNAStructViz built from this ``git`` repository, you can find these sample structures by navigating to the cloned directory and running:
```
$ cd ~/RNAStructViz/sample_structures/
$ ../src/RNAStructViz
```
After you copy the sample structure files, re-run RNAStructViz, click the "Load Files" button in the left-hand pane of the screen, and then navigate to this new local directory to select input files to load with the application. Note that the dialog that appears is capable of selecting multiple files at once by holding down CTRL (on Linux / Unix) or SHIFT (on Mac) as in any other multi-file selection GUI.

## Adding RNAStructViz to your terminal path

Let's make an alias for this command so it's easier to find and use on the system:

(**On Linux**)
```
$ echo "alias RNAStructViz=\'$(readlink -f src/RNAStructViz)'" >> ~/.bashrc
$ source ~/.bashrc
$ RNAStructViz
```
(**On Mac**)
```
$ echo "alias RNAStructViz=\'$(greadlink -f src/RNAStructViz)'" >> ~/.bash_profile
$ source ~/.bash_profile
$ RNAStructViz
```

## A tour of the features of RNAStructViz

### What does RNAStructViz do?

* It loads sample structures in CT, NOPCT, DOT and several other standard formats. The loaded samples are then grouped into folders in the left-hand-side pane according to their common base nucleotide sequences.
* After selecting an organism by clicking on its folder, the right-hand-side window pane is populated with a set of operations that can compare the different loaded samples.

### Operations on loaded structures 

After loading structures from file, users can then compare the samples for the selected organism by performing any of the following operations:

* Generate graphical [arc diagrams](https://github.com/gtDMMB/RNAStructViz/wiki/ArcDiagrams) to compare the overlap in pairings between up to three samples at once. The arc diagram window also lets users zoom and select consecutive sequences of bases to view in a [radial layout viewer](https://github.com/gtDMMB/RNAStructViz/wiki/RadialLayoutViewer) based on [ViennaRNA](https://www.tbi.univie.ac.at/RNA/).
* Compute [comparitive statistics](https://github.com/gtDMMB/RNAStructViz/wiki/StatsWindow) among all samples for the given organism given a reference structure.
* Directly view the secondary structure base pairings in our color-coded integrated [CT-file-style file viewer](https://github.com/gtDMMB/RNAStructViz/wiki/CTFileViewer) (accessed lower right-hand-side buttons in the main window).
* Export loaded samples to CT and DOT Bracket file formats starting from any [input sequence format](https://github.com/gtDMMB/RNAStructViz/wiki/FAQ#what-input-formats-are-supported) RNAStructViz supports from the [CT file viewer](https://github.com/gtDMMB/RNAStructViz/wiki/CTFileViewer) window.

## Have more questions? 

The RNAStructViz [WIKI page](https://github.com/gtDMMB/RNAStructViz/wiki) hosted here on GitHub is an excellent reference to get new users started with the functionality built into the application. The right-hand-side navigation tabs in your browser are organized alphabetically by topic into sections to help users find documentation easily. The [FAQ page](https://github.com/gtDMMB/RNAStructViz/wiki/FAQ) contains a list of common questions and issues users run into while working with RNAStructViz. If after consulting all of these documentation links you still have an unresolved question or issue running our software, you can [post a new issue](https://github.com/gtDMMB/RNAStructViz/wiki/BugReportingAndErrors) to get help with the software.
