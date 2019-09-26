# Bug reports and feature requests

All support communication, including wiki documentation edits, is logged on our GitHub [issues page](https://github.com/gtDMMB/RNAStructViz/issues).

## Before submitting a new issue

0. Update to the most recent [stable release](https://github.com/gtDMMB/RNAStructViz/releases/latest).
1. Review relevant documentation including [known limitations](https://github.com/gtDMMB/RNAStructViz/wiki/KnownLimitations).
2. Confirm it does not already appear on the [list of open issues](https://github.com/gtDMMB/RNAStructViz/issues).

Please be certain to review all of our relevant documentation on these WIKI pages before submitting a new issue. There is a list of [known limitations](https://github.com/gtDMMB/RNAStructViz/wiki/KnownLimitations) that explains workarounds for common user issues with RNAStructViz. Also, review the [list of open issues](https://github.com/gtDMMB/RNAStructViz/issues) already posted by other users before submitting a new topic to the issues queue for our developers to review. 

 On Mac OSX with Homebrew, this can be accomplished by running 
```
$ brew update
$ brew reinstall gtDMMB/core/rnastructviz
```
For installations of the software which are compiled from source without an automated package, upgrading to the latest release will require recompiling RNAStructViz [from source](https://github.com/gtDMMB/RNAStructViz/wiki/LinuxUnixInstallFromSource): 
```
$ git pull origin master
$ make clean && make
```
You may also consider upgrading to the most recent stable versions of the ``libcairo`` and ``fltk`` libraries before recompiling a new version of RNAStructViz. Recent releases of Apple's OSX have been seen to generate software crashes due to conflicts with OS internals and the cycle of ever evolving open source libraries. We provide a development package for FLTK 1.4.x which is not currently included in the official Homebrew sources on Mac to patch known graphics breakage since Mojave.

## When submitting a new issue

It is important to keep your submission of a bug report or request for a new feature as granular as possible. At minimum, each bug and/or feature should be documented in a separate issue thread. In general, the more details that you can provide about your usage of RNAStructViz, the better. Please read on for more information on how to gather this data.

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

Note that while detailed, a complete terminal dump of the compilation process which leads to an error may not give the most informative view of why you are experiencing this error. Please also do take the time to enter relevant error messages (if any) into a search engine to gather perspective on common software configuration issues before posting a new support request.

### Getting even more verbose errors with a debugger

You can locate the precise [source code](https://github.com/gtDMMB/RNAStructViz) file line numbers where RNAStructViz is failing using the ``gdb`` (on Linux) or ``lldb`` (on Mac) debugger. We will walk you through the procedure of using ``lldb`` on Mac OSX. The steps and commands issued to generate the extra debugging information are the same for ``gdb`` for Linux and other Unix systems using the GNU compiler toolchain. 

1. Launch the debugger with an argument of the program you want to debug:
```
$ lldb RNAStructViz
```
This will open a sub-shell which has its own command set for debugging the program. 

2. Type "*run*" and then go through the steps necessary to crash the *RNAStructViz* application, i.e., generate the bug you are reporting. 

3. Once the crash has occurred, the *RNAStructViz* GUI should be frozen and you should not be able to enter any new input into the application. Navigate back to the terminal you used to type "*run*". 
You should see the ``llvm`` debugger shell prompt again. Type "*bt*" at this prompt (*bt* for *backtrace*):
```
[lldb] bt
```

4. This will print a *backtrace* (or *stack trace*) of the most recent source code line numbers executed to obtain the error. Please copy and paste this backtrace information and post it along with your bug report.

**NOTE:** Some users have reported issues getting ``llvm`` to debug with *RNAStructViz*. If this happens on your system, please try to update your version of Apple's ``xcode`` to a 64-bit-compatible version if you can.