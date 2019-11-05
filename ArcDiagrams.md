# Arc Diagrams for structures

## Loading sample structures into the diagram window

We need to load some CT files (or other supported formats) from the user's computer that we can process with RNAStructViz. The required procedure is illustrated in the screenshot of the application main window shown below:

<img src="https://user-images.githubusercontent.com/22165688/68213612-e64ef180-ffa9-11e9-9eb2-96179fad6f3c.png" />

1. Click to load structures from [supported file formats](https://github.com/gtDMMB/RNAStructViz/wiki/FAQ#what-input-formats-are-supported).
2. Loaded structures appear here in folders grouped by base sequence string.
3. Time saver [configuration options](https://github.com/gtDMMB/RNAStructViz/wiki/UserThemesAndPreferences) to speed up loading structures you have already organized from previous sessions of RNAStructViz.

To compare two structures in the same arc diagram, they must have the same underlying base sequence.
Generally, we think of a specific sequence as corresponding to a particular organism. The differences in structures corresponding to different pairing data from individual samples.
Select the organism you wish to analyze with RNAStructViz.
RNAStructViz will automatically process the loaded input files and sort them into folders based on the underlying sequence base strands.
We can select one of these folders by clicking the appropriate button on the lower-left of the image above.
Once you have selected an organism by its folder, the right-hand side of the application is populated with the available CT structure file data. Note that, at any point, choosing a new organism on the left-hand-side, will allow you to consider graphical visualizations of a new set of loaded CT structures. The menu of new options is shown below:

<img src="https://user-images.githubusercontent.com/22165688/51630914-4db71b80-1f19-11e9-9d01-187839dc7900.png" />

Once you have the right-hand-side menu options displayed, click on the *Diagram* button at the top of the right-hand of the window. 

This will bring up the separate *Diagram Window* which is depicted in the image below: 

<img src="https://user-images.githubusercontent.com/22165688/51638708-181c2d80-1f2d-11e9-8357-d227c4815993.png" />

## Key features of the arc diagram window

There are several key features of the *Diagram Window*:
* The three drop-down menus at the top of the window allow you to select up to three structures to draw and compare. 
* Different colors automatically are assigned to arcs belonging to each subset of the selected structures. These colors are displayed below the drop-down menus. (A solid line indicates that arcs of this color belong to the above structure; a dotted line shows that these arcs do not belong to the structure.)  Color-coded integers to the right count arcs of each color. The colors used to highlight these arcs can be changed via [user preferences](https://github.com/gtDMMB/RNAStructViz/wiki/UserThemesAndPreferences).
* The *Export PNG* button at the upper right of the window allows you to save a copy of your current arc diagram for later reference or inclusion in papers or presentations.
* The zoom feature is activated by holding down the left mouse button and moving the mouse to enclose the rectangle you would like to magnify. The zoom feature resolution is discussed in our list of [known limitations](https://github.com/gtDMMB/RNAStructViz/wiki/KnownLimitations).