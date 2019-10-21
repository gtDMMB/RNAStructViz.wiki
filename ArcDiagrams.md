# Arc Diagrams for structures

## Loading sample structures into the diagram window

We need to load some CT files (or other supported formats) from the user's computer that we can process with RNAStructViz. The required procedure is illustrated in the screenshot of the application main window shown below:

<img src="https://user-images.githubusercontent.com/22165688/51630256-b1d8e000-1f17-11e9-9324-b8d3ab3650b5.png" />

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
* The three drop-down menus at the top of the window allow you to select up to three structures to draw and compare. Different colors automatically are assigned to arcs belonging to each subset of the selected structures. These colors are displayed below the drop-down menus. The colors used to highlight these features can be changed via [user preferences](https://github.com/gtDMMB/RNAStructViz/wiki/UserThemesAndPreferences).
* The *Export PNG* button at the upper right of the window allows you to save a copy of your current arc diagram for later reference or inclusion in papers or presentations.
* The zoom feature is activated by holding down the left mouse button and moving the mouse to enclose the rectangle you would like to magnify. The zoom feature resolution is discussed in our list of [known limitations](https://github.com/gtDMMB/RNAStructViz/wiki/KnownLimitations).

### Other schematic features

The three sets of solid and dashed bars displayed below the drop down menus underneath each selected sample help the user to compare the respective secondary structures. Consider the following diagram for *C. Elegans*: 

<img src="https://user-images.githubusercontent.com/22165688/67243460-927acf00-f425-11e9-9ff9-54939bad5daa.png" />

These bars are color coded according to the same color scheme used to depict the arcs in the main diagram in the center of the screen. If a base type (e.g., in 1 or in 1 and 2, etc.) is present in the sample, then a solid line is drawn underneath it. Conversely, if the base type is not present, the line is dotted, or broken to indicate this feature. To the right of all of the bars, there are color coded integers indicating the total numbers of shared bases of each type among all samples with solid lines for that color.