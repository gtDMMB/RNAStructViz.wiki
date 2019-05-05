# Submitting bug reports and feature requests

We strive to keep the most current releases of our software bug and error free. Even so, new user test cases and untested platforms may lead to errors for some users. We also recognize that some users may have requests for new features to improve *RNAStructViz*. The next instructions provide users with a recommended format for informing our developers about errors users experience with the application and for submitting feature requests to improve *RNAStructViz*. 

## Before submitting a new issue

We prefer that new issues reported are *kept as granular as possible*. If you consistently experience multiple bugs with your usage of *RNAStructViz*, please open a new separate issue thread for each distinct bug or feature request. Also, check the [open issues list](https://github.com/gtDMMB/RNAStructViz/issues) first to see if another user has already reported your error as an active unresolved issue, or if the new feature you want to see in an upcoming release has already been requested.

Before submitting a new bug report, please make sure that you can generate the target error using [the most recent release](https://github.com/gtDMMB/RNAStructViz/releases/latest) of *RNAStructViz*. If you are using an out-of-date version of the software, your error may have already been fixed in the latest release. 
Similarly, check the latest release of *RNAStructViz* to see if your new feature request is already included in the application before submitting a new issue. *You can install the most recent release of the software using [these instructions](https://github.com/gtDMMB/RNAStructViz/wiki#installation-quick-links).* 

## Instructions for submitting a new bug report

### Information to include in a new issue

To submit a new bug report please [add a new issue](https://github.com/gtDMMB/RNAStructViz/issues) to our tracking database which includes the following information: 
1. To help us identify platform and version you are running, execute and report the output of the command: 
```
$ RNAStructViz --about
```
2. Any information you can provide us with how you installed our software.
3. A step-by-step procedure for how we can reproduce the bugs you experience.
4. If you are able to take screenshots to document the step-by-step account of how to reproduce the bugs you are reporting, please upload those as attachments to the new issue thread. 
5. Consider uploading of copies of the CT files you are loading when the error you are reporting occurs. This extra information will allow us to track down the errors ourselves efficiently.

### Getting even more verbose errors

You can get the precise [source code](https://github.com/gtDMMB/RNAStructViz) file line numbers where *RNAStructViz* is failing using the ``gdb`` (on Linux) or ``lldb`` (on Mac) debugger. We will walk you through the procedure of using ``lldb`` on Mac OSX. The steps and commands issued to generate the extra debugging information are the same for ``gdb`` for Linux and other Unix systems. 

1. Launch the debugger with an argument of the program you want to debug:
```
$ lldb RNAStructViz
```
This will open a sub-shell which has its own command set for debugging the program. 

2. Type "*run*" and then go through the steps necessary to crash the *RNAStructViz* application, i.e., generate the bug you are reporting. 

3. Once the crash has occurred, the *RNAStructViz* GUI should be frozen and you should not be able to enter any new input into the application. Navigate back to the terminal you used to type "*run*": 
```
[lldb] run
```
You should see the ``llvm`` debugger shell prompt again. Type "*bt*" at this prompt (*bt* for *backtrace*):
```
[lldb] bt
```

4. This will print a *backtrace* (or *stack trace*) of the most recent source code line numbers executed to obtain the error. Please copy and paste this backtrace information and post it along with your bug report.

**NOTE:** Some users have reported issues getting ``llvm`` to debug with *RNAStructViz*. If this happens on your system, please try to update your version of Apple's ``xcode`` to a 64-bit-compatible version.