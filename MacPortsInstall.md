# MacPorts installation of RNAStructViz on out-dated MacOS (requires sudo access)

## Rationale 

The primary developer recently bought a cheap refurbished MacBook. It runs a much older version of MacOS (12) that is not well supported by Homebrew. This is the message I get running ``brew`` from the commandline (see [issue 108](https://github.com/gtDMMB/RNAStructViz/issues/108)):
```bash
Warning: You are using macOS 12.
We (and Apple) do not provide support for this old version.
You may have better luck with MacPorts which supports older versions of macOS:
https://www.macports.org
```

## Installation of MacPorts on older MacOS - Preliminaries

See the [documentation here](https://www.macports.org/install.php#installing) and [here](https://guide.macports.org/) 
for the latest source release of MacPorts. 

To install the base of MacPorts, run the following:
```bash
$ brew install wget coreutils
$ wget https://github.com/macports/macports-base/releases/download/v2.11.6/MacPorts-2.11.6.tar.bz2
$ tar xjvf MacPorts-2.11.6.tar.bz2
$ cd MacPorts-2.11.6
$ ./configure && make && sudo make install
$ chmod +x ./src/port/port
# $ sudo chsh -s /bin/bash $(whoami)
$ echo -e "\nalias port='$(greadlink -f .)/src/port/port'\n" >> ~/.bashrc && source ~/.bashrc 
$ echo -e "\nexport PATH=\"/opt/local/bin:$PATH\"" >> ~/.bashrc && source ~/.bashrc
$ sudo port -v selfupdate
```

## Installing RNAStructViz with MacPorts - TODO/Not-Yet-Working

Run the following to download the portfile formulas: 
```bash
$ brew update
$ sudo port install llvm-12
$ brew tap gtdmmb/core
$ brew install gtdmmb/core/macportsfltkwithcairo
$ brew install gtdmmb/core/viennarna
# TODO ...
$ brew install gtdmmb/core/rnastructviz
```

## Unused working instructions:

```bash
#$ sudo port install swig
#$ sudo port install llvm-12
#$ cd ~
#$ mkdir rnastructviz-portfiles && cd rnastructviz-portfiles
#$ wget https://raw.githubusercontent.com/gtDMMB/homebrew-core/refs/heads/master/macports/macports-fltk
#$ wget https://raw.githubusercontent.com/gtDMMB/homebrew-core/refs/heads/master/macports/macports-viennarna
#$ wget https://raw.githubusercontent.com/gtDMMB/homebrew-core/refs/heads/master/macports/macports-rnastructviz
#$ portindex
```
Next, run the following (in the same working directory as above) to install RNAStructViz:
```bash
# TODO: Install dependencies with port and then use brew
$ sudo port install macports-rnastructviz
$ RNAStructViz
```