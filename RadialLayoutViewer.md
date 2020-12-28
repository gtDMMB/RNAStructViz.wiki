# The integrated radial layout viewer

In the same way as we provide a [CT file viewer](https://github.com/gtDMMB/RNAStructViz/wiki/CTFileViewerDocs) in RNAStructViz, we also provide a limited radial layout viewer which is used to focus on a zoomed region of the structure. This radial layout viewer can be accessed from within the [diagram window](https://github.com/gtDMMB/RNAStructViz/wiki/ArcDiagrams) by first zooming in on an inclusive range of bases around the circle:

<img src="https://user-images.githubusercontent.com/22165688/68208380-075e1500-ff9f-11e9-9156-43bba81dc91d.png" />

If the user then presses SHIFT+R, this keypress action brings up a dialog like the following: 

<img src="https://user-images.githubusercontent.com/22165688/69220455-07374b00-0b43-11ea-87ed-3a44b2da2ace.png" />

When you select the specific CT file to zoom in on radially, or just press ENTER for the default, this action brings up a radial layout viewer like the following: 

<img src="https://user-images.githubusercontent.com/22165688/68733513-eb610180-05a4-11ea-8338-c2f05997d63c.png" />

Every tenth base is intentionally labeled with the base index as a reference point for users. Users can scale the highlighted section in the radial layout viewer by clicking the zoom out / in (*&lt;&lt; / &gt;&gt;*) buttons at the top right corner of the window. Pressing the *Reset* button at the top of the window resets the diagram to its original state. This can be useful if successive zoom in-out operations leave the diagram too pixelated for analysis. 

Note that the radial layout is *zoomed*, meaning that only the zoomed-in portions of the structure are shown in color, with grayed-out sections surrounding the highlighted region. Base pair regions which are too large to display will generate an error when trying to show them with the radial layout viewer. See our [known limitations page](https://github.com/gtDMMB/RNAStructViz/wiki/KnownLimitations) for more information on our decision for a maximum subsequence length in the radial layout viewer (<= 500 bases). 

## Implementation notes and algorithms in the source code 

One of the dependencies we bring in with RNAStructViz is the ViennaRNA [RNAlib-v2 package](https://www.tbi.univie.ac.at/RNA/ViennaRNA/doc/html/index.html) in C++. We use the basic [plotting algorithms](https://www.tbi.univie.ac.at/RNA/ViennaRNA/doc/html/group__plotting__utils.html) to generate the radial layout coordinates via the ``PLOT_TYPE_SIMPLE`` algorithm (see [official RNAlib documentation](https://www.tbi.univie.ac.at/RNA/ViennaRNA/doc/html/group__plot__layout__utils.html#gae6d17b9f0a53cf5205a9181e0f8422e9) of this plot type). Once we use the library functionality to get the XY-plot coordinates via the [``simple_xy_coordinates()`` method](https://www.tbi.univie.ac.at/RNA/ViennaRNA/doc/html/group__plotting__utils__deprecated.html#gaf4b9173e7d3fd361c3c85e6def194123), then we use our own custom coded display functions using the ``libcairo`` vector graphics routines to draw them out to the GUI window for users to view in realtime. An official publication documenting and summarizing the algorithms used by ViennaRNA and ``RNAlib2`` is found in the article titled [*ViennaRNA Package 2.0*](https://almob.biomedcentral.com/articles/10.1186/1748-7188-6-26) by R. Lorenz et. al. (*Algorithms for Molecular Biology* volume **6**, Article number: 26 -- 2011). 

One question that comes up in interpreting the visualizations we provide in RNAStructViz is how the corresponding plots we offer display [pseudo-knots](https://rfam.org/family/RF01096) in secondary structures. Note that the coordinates we generate are in effect the same as users can obtain by using the [ViennaRNA ``RNAfold`` utility](https://www.tbi.univie.ac.at/RNA/RNAfold.1.html). Consider the output of the following command using our sample file from the [RFam database (RF01096 -- Hepatitis A virus)](https://rfam.org/family/RF01096/alignment/html) (contents of DBN also reproduced below):
```bash
$ RNAfold -v hepatitis-rfam.fasta 
Processing 1. input file "hepatitis-rfam.fasta"
UUAAACAAAUUUUCUUAAAAUUUCUGAGGUUUGUUUAUUUCUUUUAU-CAGUAAAU
.((((((((((((............))))))))))))................... ( -6.60)
```
The image of the output postscript file (leftmost, upper) is compared with the visual plot layout generated using RNAStructViz (rightmost) below:

<img src="https://user-images.githubusercontent.com/22165688/103239240-f1d24a00-491a-11eb-8ea5-e5d2a429eab8.png" width="550" />

This diagram provides an effective comparison of the way RNAStructViz plots pseudo-knots compared to standardized tools. That is, up to an affine transformation, or rotation of coordinates in the plane, visual inspection should be the same for this type of substructural feature. Note, of course, that we must actually have access to the secondary structure in addition to the bases from a FASTA-file type specification. In our case, the structure was sampled and generated with the ViennaRNA command line utility ``RNAfold`` (as above).
