# Draft of the RNAStructViz application note

**RE:** A target draft length of 1-2 typeset pages for the typical application note submission to *Bioinformatics*. 

## Article metadata 

### PROPOSED TITLE: The RNAStructViz software application for easy graphical RNA structure comparison
### AUTHORS: Christine Heitsch, Maxie D. Schmidt, Anna Kirkpatrick
### ABSTRACT.

## Introduction

### Our view on open source software philosophy

Active proponents of OSS, which includes ... 
Open source software which is natively supported by our group on Mac, Linux (tested on Ubuntu, Mint and CentOS, among a couple of others), and OpenBSD (TODO). Mac users are also afforded the option to work with an out-of-the-box Homebrew installer to get the application easily up in running in minutes on their systems. (Mention that researchers running on the Mac OSX platform are our core target audience?)  

Benefits from our development process and intentionally choosing to work with (or at least readily provide user access to) standard libraries including FLTK and libcairo for graphics include the following: 
* Our use of FLTK for a windowing / GUI toolkit provides a lightweight and portable framework for communicating the front-end UI for RNAStructViz to our users. 
* GitHub-based source code storage and revisioning (perhaps Anna can come up with a better few words to work with here?) 
* Portably constructed and writtem in C++ with freeware graphics which have been customized and fine tuned with the OSS GIMP image software suite

* improved source code style, graphics, and UI are at the forefront of our recent efforts to modernize this application and bring it up to our expectations for production-ready research software in DM / biology.


There already exist large databases of structure and microorganism CT files which can be readily downloaded and hotplugged into the graphics routines provided by our application (cite these?).  

## Core features of the application

## Figures and miscellaneous live-action screenshots

## Conclusions

### Acknowledgements

Many part time professional, graduate, and undergraduate collaborators over the past several years have collectively come together to make RNAStructViz the useful and complete software utility (tool for the veracious computationaly biologist?) we feel it is today. In particular, the authors of this note would like to thank (TODO: complete list of collaborators) for their work in building our OSS project. Formally sponsored contributions to the application at GA Tech have also been made possible due to recent funding of the 2018-2019 graduate student developers by (NSF / NIH grant numbers here ...)