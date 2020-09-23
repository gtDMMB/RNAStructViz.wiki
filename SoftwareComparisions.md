# Comparison of graphical software for RNA secondary structure analysis

## List of related software

We compare related graphically oriented software for RNA secondary structure comparison including the following applications:
1. [R-chie](https://www.e-rna.org/r-chie/): Produces various forms of arc diagrams for secondary structures 
2. [VARNA](http://varna.lri.fr/): Java-applet-based viewer of radial layout diagrams for secondary structures 
3. [RNAbows](http://rna.williams.edu/rnabows/): Web interface combining multiple RNA software packages 
4. [Forna](http://rna.tbi.univie.ac.at/forna/): RNA secondary structure visualization using a force directed graph layout 
5. [jViz.rna](http://jviz.cs.sfu.ca): Supports a GUI based view of radial diagrams for structures and pseudo knot visualization 

## Feature-by-feature comparison chart notation

The following tables compare the features of other software applications with 
visualization features similar to that of RNAStructViz. In the table, the columns denote 
inclusion of the features listed to the left as rows. We use :heavy_check_mark: to denote that 
a particular application implements a key feature specification, :x: to denote that an application 
does not implement a key listed feature, and :wavy_dash: to denote a partial implementation. We also use :boom: or :wavy_dash: to denote partial OS platform support, e.g., Windows support *should work*, but is not confirmed by our tests. Where possible, we attempt to annotate the wide bins we use to classify the features of these applications with footnotes given below the table. This table was last compiled in August of 2020 with the current feature set implemented by each program.

## Tables of features supported by each application

### Platform and availability

| Feature \\ Application                | RNAStructViz       | R-chie             | VARNA              | RNAbows            | Forna | jViz.rna | 
| ------------------------------------- | ------------------ | ------------------ | ------------------ | ------------------ | ----- | ----- |
| Mac OSX support                       | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| Linux / Unix support                  | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| Windows support                       | :boom:             | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| Open source software?                 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: | :heavy_check_mark: | :wavy_dash: **[1]** |
| License                               | GPL-V3              | GPL-V3              | GPL                | None |  Apache | GPL |
| Core programming language?            | C++                | R | Java | :question: | Python, JavaScript | Java (binary distribution) |
| Requires external libraries?          | :heavy_check_mark: | :wavy_dash: (within R) | :heavy_check_mark: | :x: | :wavy_dash: **[2]** | :heavy_check_mark: |

#### Notes: 

**[1]**: If you use jViz.Rna or images created from jViz.Rna in your work or publications, you must cite their article as credit for the original derivative work they have done with open source software (vanilla GPL). The source is not freely available on the downloads site.

**[2]**: External and portable javascript libraries that are easy and seamless to import

### Software usability criteria

| Feature \\ Application                | RNAStructViz       | R-chie             | VARNA              | RNAbows            | Forna | jViz.rna |
| ------------------------------------- | ------------------ | ------------------ | ------------------ | ------------------ | ----- | ----- |
| Graphical user interface (GUI)        | :heavy_check_mark: | :wavy_dash: | :heavy_check_mark: | :heavy_check_mark: |  :heavy_check_mark: | :heavy_check_mark: |
| Command line interface (CLI)          | :wavy_dash: **[1]** | :heavy_check_mark: (standard R language CLI) | :x: | :x: | :x: | :x: |
| Web interface                         | :x:                | :heavy_check_mark: | :x: | :heavy_check_mark: | :heavy_check_mark: | :x: |
| Multi-window interface                | :heavy_check_mark: | :x: | :wavy_dash:| :x: | :x: | :wavy_dash: |
| Can compare two structures at once    | :heavy_check_mark: | :heavy_check_mark: | :x: | :heavy_check_mark: |  :heavy_check_mark: **[2]** | :x: |
| Can compare three structures at once  | :heavy_check_mark: | :x: | :x: | :x: | :heavy_check_mark: **[2]** | :x: |
| Can compare 4+ structures at once     | :x:                | :x: | :x: | :x: | :heavy_check_mark: **[2]** | :x: |
| Allows specialized colorings of structures?  | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: | :heavy_check_mark: | :heavy_check_mark: |

#### Notes: 

**[1]**: Supports extended options and settings that can be configured on the command line at runtime

**[2]**: We make a point to contrast with the support for structural comparisons in RNAStructViz. The FORNA library (and online demo site) allows an arbitrary number of structures to visualized on-screen at a single time. At the time of this comparison, the software does not enable users to make live comparisons between common base pairs for structures with the same base sequences. Consult the [developer documentation](https://github.com/ViennaRNA/fornac) for its capabilities for reference.

### Support of standard text formats for secondary structures

| Feature \\ Application                | RNAStructViz       | R-chie             | VARNA              | RNAbows            | Forna | jViz.rna |
| ------------------------------------- | ------------------ | ------------------ | ------------------ | ------------------ | ----- | ----- |
| Supports CT files                     | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: | :x: | :heavy_check_mark: |
| Supports DOT (Dot Bracket) files      | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: | :wavy_dash: **[3]** | :heavy_check_mark: **[1]** |
| Structure text file viewer bundled?  | :heavy_check_mark: | :x: | :heavy_check_mark: **[2]** | :x: | :x: | :x: |
| Requires specialized format to run?   | :x:                | :x: | :x: | :x: | :wavy_dash: | :x: |
| Ability to convert to other structure formats (non-image)? | :heavy_check_mark: | :x: | :x: | :x: | :x: | :heavy_check_mark: |
| Ability to edit sequence data?        | :x:                | :x: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |

#### Notes: 

**[1]**: Requires a specialized *.dbf* file extension in the format in place of more standard *.dot* or *.dbn*

**[2]**: Has an integrated editor for the base sequences and pairing data that users can use as a viewer

**[3]**: Uses a hybrid of this notation passed by separate strings at runtime

### Graphical views available in the software and diagram type support

| Feature \\ Application                | RNAStructViz       | R-chie             | VARNA              | RNAbows            | Forna | jViz.rna | 
| ------------------------------------- | ------------------ | ------------------ | ------------------ | ------------------ | ------------------ | ----- |
| Ability to generate comparitive stats | :heavy_check_mark: | :heavy_check_mark: **[4]** | :x: | :heavy_check_mark: | :x: | :x: |
| Plots circular arc diagrams           | :heavy_check_mark: | :heavy_check_mark::heavy_plus_sign: | :x: | :heavy_check_mark: | :x: | :wavy_dash: **[1]** |
| Plots labeled radial diagrams         | :heavy_check_mark: | :x: | :heavy_check_mark::heavy_plus_sign: | :x: | :heavy_check_mark: | :heavy_check_mark: |
| Plots linear diagrams                 | :x: | :heavy_check_mark: | :x: | :wavy_dash: **[3]** | :x: | :x: |
| Other diagram types supported         | :heavy_check_mark: **[2]** | :heavy_check_mark: | :x: | :heavy_check_mark: | :x: | :x: |

#### Notes: 

**[1]**: To a certain extent with pseudo knotted structures

**[2]**: ROC plots can be viewed in the statistics window

**[3]**: Plots four distinct types of hybrid arc diagrams along an axis

**[4]**: Incorporated as part of the plot legends
