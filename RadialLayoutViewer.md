# The integrated radial layout viewer

In the same way as we provide a [CT file viewer](https://github.com/gtDMMB/RNAStructViz/wiki/CTFileViewerDocs) in RNAStructViz, we also provide a limited radial layout viewer which is used to focus on a zoomed region of the structure. This radial layout viewer can be accessed from within the [diagram window](https://github.com/gtDMMB/RNAStructViz/wiki/ArcDiagrams) by first zooming in on an inclusive range of bases around the circle:

<img src="https://user-images.githubusercontent.com/22165688/68208380-075e1500-ff9f-11e9-9156-43bba81dc91d.png" />

If the user then presses SHIFT+R, this keypress action brings up a dialog like the following: 

<img src="https://user-images.githubusercontent.com/22165688/56310663-731f8400-611a-11e9-97e4-c06487d0f8d2.png" />

When you select the specific CT file to zoom in on radially, or just press ENTER for the default, this action brings up a radial layout viewer like the following: 

<img src="https://user-images.githubusercontent.com/22165688/56841247-98b73680-685a-11e9-8674-00cf6617c538.png" />

Every tenth base is intentionally labeled with the base index as a reference point for users. Users can scale the highlighted section in the radial layout viewer by clicking the zoom out / in (*&lt;&lt; / &gt;&gt;*) buttons at the top right corner of the window. Pressing the *Reset* button at the top of the window resets the diagram to its original state. This can be useful if successive zoom in-out operations leave the diagram too pixelated for analysis. 

Note that the radial layout is *zoomed*, meaning that only the zoomed-in portions of the structure are shown in color, with grayed-out sections surrounding the highlighted region. Base pair regions which are too large to display will generate an error when trying to show them with the radial layout viewer. See our [known limitations page](https://github.com/gtDMMB/RNAStructViz/wiki/KnownLimitations) for more information on our decision for a maximum subsequence length in the radial layout viewer (<= 500 bases). 