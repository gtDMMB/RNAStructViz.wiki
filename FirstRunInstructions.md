# Instructions for new users

## First-run welcome dialog display

To get users up and running with RNAStructViz, the first time the application runs, it displays a welcome 
dialog of the following form:

<img src="https://user-images.githubusercontent.com/22165688/68347840-2efbcd00-00c6-11ea-8b42-49baa7ca7528.png" width="650" />

This dialog can always be accessed again by clicking on the circled help (question mark) button at the top right of the left-hand-side main window pane. The dialog will display every time you start RNAStructViz until you turn off this behavior. Using this welcome dialog screen, you can easily copy the link to the [front page of this WIKI](https://github.com/gtDMMB/RNAStructViz/wiki) to your desktop clipboard. Users can also skip the [manual terminal instructions](https://github.com/gtDMMB/RNAStructViz/wiki/FirstRunInstructions/_edit#copy-sample-structures-to-your-home-directory-manually-with-a-terminal) for copying our set of sample structure files directly into your home directory by clicking a button. When users access the welcome dialog by clicking on the help button at the top of the application window, you will also be able to view a quick-start tour of the features of RNAStructViz by clicking on one of the displayed buttons.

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

## Tour of the features of RNAStructViz


