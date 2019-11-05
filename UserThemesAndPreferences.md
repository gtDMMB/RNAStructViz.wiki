# Configuring themes and global preferences

## Configuration options window
We will provide a step-by-step guide for new users to RNAStructViz with annotated screenshots to explain how to configure the application. First of all, navigate from the RNAStructViz main navigation window by pressing the *User Config* button to open the user preferences dialog:

<img src="https://user-images.githubusercontent.com/22165688/68223753-5c0f8900-ffbb-11e9-9bb3-2e4102e8773e.png" />

There are a few noticeable components for user preferences with respect to our guide here: 
* Standard directories to search for CT, DOT, BPSEQ, and [helix-triple](https://github.com/gtDMMB/RNAStructViz/wiki/HelixTripleFileFormat) input files
* A global standard directory for where to store exported files and PNG images 
* A [strftime-formattable](http://www.cplusplus.com/reference/ctime/strftime/) PNG image format string for use with the [Diagram Window](https://github.com/gtDMMB/RNAStructViz/wiki/GraphicalArcViz) 
* Customization for the FLTK themes (or schemes) for skinning on-screen widgets like buttons and labels
* The color profile which is employed by the application in an effort to provide custom themes tuned to user preferences

The top several options in the *User Preferences* dialog window should be self-explanatory enough for how to configure these settings and preferences. The lower portion of this dialog (diagrammed below) provides theme and color customization options available to users: 

<img src="https://user-images.githubusercontent.com/22165688/51654507-4407d500-1f66-11e9-907d-e24cef318af4.png" />

It is also possible to customize the colors used to highlight the structural features in the [arc diagrams](https://github.com/gtDMMB/RNAStructViz/wiki/ArcDiagrams) as seen in the middle section of the image below:
A visual overview of the stock themes bundled for users with RNAStructViz is viewed at [this link](https://github.com/gtDMMB/RNAStructViz/wiki/Themes).

<img src="https://user-images.githubusercontent.com/22165688/68219878-b8bb7580-ffb4-11e9-948c-addd9b9f1ac8.png" />

The last section of the preferences window contains checkboxes to accomplish the following configuration operations:
* Reset the setting to display the first-time-run messages that ship with a new install or fresh config directory for RNAStructViz.
* Use all default structure folder name suggestions when loading files. This option can save time when many structures are imported at once, but is not recommended for long-term use since the folder names produced can be misleading when the input files are not descriptively named and are lacking comments with names and/or accession numbers for the structure. 
* Remember folder names (if the user confirms to save them) of structures encountered in previous sessions of RNAStructViz. The button to the far right of this check box will make a back up of the local config file used to store the current hash table of these names and then unlink it so the folder names for saved structures can be reset.
