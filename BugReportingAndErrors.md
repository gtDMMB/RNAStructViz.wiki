# Instructions for users to submit bug reports for RNAStructViz

<img src="https://user-images.githubusercontent.com/22165688/55254517-7071f300-522e-11e9-9102-9bb3fd6cc7a5.png" />

*RNAStructViz* is a software application which is and has been under active development for some time now. While we strive to keep the most current releases of our software bug and error free, occasionally errors, test cases, and untested platform support may lead to user errors that appear in day-today usage. The next instructions are intended to provide users with a mechanism for letting the developers of *RNAStructViz* know about any consistent and intermittent errors that you experience while using the application. *We highly encourage you to submit a bug report to us if there is a consistent error in your use of the software, or if there is a user-level feature that you feel would make your user experience with RNAStructViz better!* 

## Submitting a new bug report issue on GitHub

Before submitting a new bug report, please make sure that you can generate the target error using [the most recent supported release](https://github.com/gtDMMB/RNAStructViz/releases/latest) of the *RNAStructViz* software. You can install the most recent release of the software using [these instructions](https://github.com/gtDMMB/RNAStructViz/wiki#installation-quick-links). 
To submit a new bug report, please [add a new issue](https://github.com/gtDMMB/RNAStructViz/issues) to our tracking database on the [RNAStructViz GitHub page](https://github.com/gtDMMB/RNAStructViz). Please include the following information so we can identify platform and version you are running:
```
$ RNAStructViz --about
```
Additionally, any information you can provide us with how you installed our software, how we can reproduce the bugs you experience (step-by-step is most useful), and even uploading of copies of the CT files you are loading when the error occurs will allow us to track down the errors ourselves efficiently and effectively. If you are able to take screenshots in your step-by-step account of how to reproduce the bugs you are reporting, please upload those as well into the issue thread you create. 

**NOTE:** We prefer that bugs reported as new issues are *kept as granular as possible*. That is to say that if you are consistently experiencing multiple unrelated bugs with your usage of *RNAStructViz*, please open a new separate issue thread for each distinct bug. Also, check the open issues list first to see if another user has already reported your error as an active issue.

## Getting even more verbose errors with gdb or lldb

You can get the actual line numbers where *RNAStructViz* is failing using the ``gdb`` (on Linux) or ``lldb`` (on Mac) debugger. We will walk you through the procedure of using ``lldb``, though the steps and commands issued are the same for ``gdb``. First, launch the debugger with an argument of the program you want to debug:
```
$ lldb RNAStructViz
```
Next, at the subshell opened by ``lldb``, type "*run*" and then go through the steps necessary to crash the *RNAStructViz* application. At this point, type "*bt*" into the ``lldb`` subshell. This will print a backtrace of the most recent line numbers executed to obtain the error. Please copy and paste this backtrace information along with your bug report.
