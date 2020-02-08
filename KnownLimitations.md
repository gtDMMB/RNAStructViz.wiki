# Known limitations

## 1. Mac OSX support: 

Due to limitations on our testing hardware, we are only able to officially support the most recent releases of Mac OSX (curently >= 10.14). Please [post a new issue](https://github.com/gtDMMB/RNAStructViz/wiki/BugReportingAndErrors) if you experience installation problems running OSX 10.12 or higher (versions still supported by Apple) and we will try to help. 
## 2. Navigator window resizing: 

The main window launched when the application is first run does not resize. In our tests allowing variable resizing of this window can lead to unpredictable display results. If you run into any issues with the main window clipping scrollbars or other essential parts of the screen that you need for usage of the program, please contact us over email or [file a new support issue request](https://github.com/gtDMMB/RNAStructViz/wiki/BugReportingAndErrors)!

## 3. Maximum sequence display length in the radial layout viewer: 

The maximum subsequence length highlighted by the radial layout viewer (SHIFT+R from the [Diagram Window](https://github.com/gtDMMB/RNAStructViz/wiki/ArcDiagrams)) is limited to <= 500 bases. Figures that involve substantially more bases than 500 tend to display poorly in our tests. Try to select a smaller region in the zoom window to focus on.

## 4. Maximum sample sizes: 

Only a maximum of 20 samples may be contained in any single file in the [Boltzmann file format](https://github.com/gtDMMB/RNAStructViz/wiki/BoltzmannFileFormat). This decision has been made to limit potential crashes and system memory issues that may arise in the typical use case of this file format where thousands of samples are generated per file.

## 5. The zoom box in the diagram window disappears when refocusing the window: 

See the [FAQ entry](https://github.com/gtDMMB/RNAStructViz/wiki/FAQ#why-does-the-zoom-box-in-the-diagram-window-disappear-when-i-refocus-the-window) about this limitation for a proposed solution. 

## 6. Zoom resolution in the diagram window: 

The resolution of the zoom subwindow found in the diagram window (see below) is low resolution by design. This design choice allows the user to zoom in on a particular segment (range) of base indices around the circle in the diagram window display, which can then be combined with SHIFT+G or SHIFT+R to open either a CT file viewer window focused on that base pair range, *OR* a radial display viewer of the structure highlighting that base pair range. The low resolution display of the zoom subwindow optimizes the running time spent by successive zoom operations.

<img src="https://user-images.githubusercontent.com/22165688/68208380-075e1500-ff9f-11e9-9156-43bba81dc91d.png" width="500" />

## 7. Loading of duplicate structures: 

RNAStructViz will not load duplicate *FILES* (e.g., files on disk with the same basename), but it will by default load duplicate structures. If you do not want the application to load duplicate *STRUCTURES* even though they are specified in different *FILES*, then you can check the highlighted (circled in red) checkbox in the "*Load Files*" dialog shown below:

<img src="https://user-images.githubusercontent.com/22165688/70824285-f24f7f80-1daf-11ea-8dc3-baf55af30f99.png" />

## 8. Accuracy of the tick marks in the arc diagram viewer window:

There are known rounding issues that happen when trying to place the ends of the base pair arcs in the [arc diagram viewer](https://github.com/gtDMMB/RNAStructViz/wiki/ArcDiagrams) in precisely the expected location around the bounding circle. It also clutters the display, and hence makes the diagrams less reusable, to have too many tick markers around the bounding circle in these diagrams. Thus we settle for a middle ground and place approximately **12** evenly spaced tick markers around the bounding circle (see example below). This design decision somewhat limits the ability to obtain fine-grained information about the pair base position locations from the arc diagram viewer. To see exact base pairing specifications for the structures displayed in these diagram types, use the [CT-style file viewer](https://github.com/gtDMMB/RNAStructViz/wiki/CTFileViewer), which can be launched from the [arc diagram window](https://github.com/gtDMMB/RNAStructViz/wiki/ArcDiagrams) on a zoomed region by pressing the key combination of **&lt;CTRL+G&gt;**. 

### Example

In the following example, we use the variant of the *O. nivara* structure referenced in [issue #85](https://github.com/gtDMMB/RNAStructViz/issues/85) to demonstrate how the precise base index positions can be muddled by taking a singular view of only looking at the arc diagram window in RNAStructViz: 

<img src="https://user-images.githubusercontent.com/22165688/74078036-6f375800-49f3-11ea-872c-1941a510dd05.png" />

The CT viewer perspective, on the other hand, gives a less coarse view of the overlapping arc trends we are seeing above: 

<img src="https://user-images.githubusercontent.com/22165688/74078075-ed93fa00-49f3-11ea-958e-6290d3f66821.png" />