# A catalog of known limitations of RNAStructViz

This page provides a listing of known limitations of the *RNAStructViz* software for users. These issues are intended to serve as documentation and alert users to potential problems they may run into with our software before they arise in day-to-day usage.

## Known limitations

1. *Mac OSX support:* Due to limitations on our testing hardware, we are only able to officially support the most recent releases of Mac OSX (curently >= 10.14). Please [post a new issue](https://github.com/gtDMMB/RNAStructViz/wiki/BugReportingAndErrors) if you experience installation problems running OSX 10.12 or higher which are release versions still supported by Apple. 
2. *Main window resizing:* The main window launched when the application is first run does not resize. This behavior is intentional as in our tests allowing variable resizing of this window can lead to unpredictable display results. If you run into any issues with the main window clipping scrollbars or other essential parts of the screen that you need for usage with the program, please contact us or [file a new support issue](https://github.com/gtDMMB/RNAStructViz/wiki/BugReportingAndErrors)!
3. *Zoom resolution in the diagram window:* The resolution of the zoom subwindow found in the diagram window (see below) is intentionally low resolution. This intentional behavior allows the user to zoom in on a particular segment (range) of base indices around the circle in the diagram window display, which can then be combined with **&lt;SHIFT+G&gt;** or **&lt;SHIFT+C&gt;** to open either a CT file viewer window focused on that base pair range, *OR* a radial display viewer of the structure highlighting that base pair range. The low resolution display of the zoom subwindow is a design choice made to optimize the running time speed of the zooming operations.
4. *Maximum sequence display length in the radial layout viewer*: The maximum subsequence length highlighted by the radial layout viewer (**SHIFT+R** from the Diagram Window) is set to <= 500 bases.

<img src="https://user-images.githubusercontent.com/22165688/55252442-5b469580-5229-11e9-8fac-cbef380070e7.png" />