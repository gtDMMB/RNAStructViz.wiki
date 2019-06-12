# Generating Arc Diagrams

We will first need to load some CT files (or other supported formats) from the user's computer which we can then process with RNAStructViz. The procedure for doing this is illustrated in the schematically diagrammed screenshot of the application main window shown below:

<img src="https://user-images.githubusercontent.com/22165688/51630256-b1d8e000-1f17-11e9-9324-b8d3ab3650b5.png" />

In order to compare two structures in the same arc diagram, they must have the same underlying sequence.
Generally, we think of a specific sequence as corresponding to a particular organism, the differences in structures corresponding to different pairing data from individual samples.

Using this terminology, we need to select the organism we wish to analyze with RNAStructViz.
RNAStructViz will automatically process the loaded CT files and sort them into folders based on the underlying sequence.
We can select one of these folders by clicking on the appropriate button on the lower-left of the image above.
Once we have selected an organism/folder, the right-hand side of the application will be populated with the available CT structure files. Note that, at any point, choosing a new organism button on the left-hand-side (as we just did) will allow us to consider graphical visualizations of a new set of loaded CT structures. The menu of new options is shown below:

<img src="https://user-images.githubusercontent.com/22165688/51630914-4db71b80-1f19-11e9-9d01-187839dc7900.png" />

Once you have the right-hand-side list of menu options displayed successfully, click on the *Diagram* button near the top of the right half of the window. 

This will bring up the separate *Diagram Window* which is again schematically depicted in the image below: 

<img src="https://user-images.githubusercontent.com/22165688/51638708-181c2d80-1f2d-11e9-8357-d227c4815993.png" />

There are several key features of the *Diagram Window*:
* The three drop-down menus at the top of the window allow you to select up to three structures to draw and compare. Note that different colors are automatically assigned to arcs belonging to each subset of the selected structures. These colors are displayed under the drop-down menus. The colors used to highlight these features can be configured via [user preferences](https://github.com/gtDMMB/RNAStructViz/wiki/UserThemesAndPreferences).
* In the upper right of the window, the *Export PNG* button allows you to save a copy of your current arc diagram for later reference or inclusion in papers or presentations.
* The zoom feature is accessed by holding down the primary mouse button and moving the mouse to enclose the rectangle you would like to magnify. The zoom feature is intentionally low-resolution as described in our list of [known limitations](https://github.com/gtDMMB/RNAStructViz/wiki/KnownLimitations).