# Comparison of graphical software for RNA secondary structure analysis

## List of related software

We compare related graphically oriented software for RNA secondary structure comparison including the following applications:
1. [R-chie](https://www.e-rna.org/r-chie/): Produces various similar forms of arc diagrams for secondary structures (package and graphical library based on the [R language](https://www.r-project.org/about.html))
2. [VARNA](http://varna.lri.fr/): Java-applet-based viewer of radial layout diagrams for secondary structures
3. [RNAbows](http://rna.williams.edu/rnabows/): Web interface combining multiple RNA software packages
4. [Forna](http://rna.tbi.univie.ac.at/forna/): RNA secondary structure visualization using a force directed graph layout (hosted by the ViennaRNA site)
5. [jViz.rna](http://jviz.cs.sfu.ca): Supports a GUI based view of radial diagrams for structures and pseudo knot visualization

## Feature-by-feature comparison chart notation

The following tables compare the features of other software applications with 
visualization features similar to that of RNAStructViz. In the table, the columns denote 
inclusion of the features listed to the left as rows. We use :heavy_check_mark: to denote that 
a particular application implements a key feature specification, :x: to denote that an application 
does not implement a key listed feature, and :wavy_dash: to denote a partial implementation. We also use :boom: or :wavy_dash: to denote partial OS platform support, e.g., Windows support *should work*, but is not confirmed by our tests. Where possible, we attempt to annotate the wide bins we use to classify the features of these applications with footnotes given below the table. This table was last compiled in August of 2020 with the current feature set implemented by each program.

## Tables of features supported by each application

### Platform and availability

| Feature \\ Application                | RNAStructViz       | Vienna             | R-chie             | VARNA              | RNAbows            | Forna |
| ------------------------------------- | ------------------ | ------------------ | ------------------ | ------------------ | ------------------ | ----- |
| Mac OSX support                       | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :boom:             | :heavy_check_mark: | :heavy_check_mark: | 
| Linux / Unix support                  | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :boom:             | :heavy_check_mark: | :heavy_check_mark: | 
| Windows support                       | :boom:             | :boom:             | :boom:             | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | 
| Open source software?                 | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :wavy_dash: (distributed as JAR source file) | :x: | :heavy_check_mark: | 
| License                               | GPLv3              | Free (custom)      | GPLv3              | GPL                | N/A |  Apache | 
| Core programming language?            | C++                | C/C++              | R (R-CRAN package) | Java (web applet syntax) | :question: | Python, JavaScript | 
| Requires external libraries?          | :heavy_check_mark: | :x:                | :wavy_dash: (within R) | :x: | N/A | N/A | 
| Ease of install from source (Max / 5) | 3.5                | 4                  | 4                  | 1 | 5 | 5 | 
| Overall similarity to RNAStructViz    | N/A                | 2                  | 3.5                | 2 | 3.5 | 2.5 | 

#### Notes: 

**[1]**: TODO

**[2]**: TODO

**[3]**: TODO

**[4]**: TODO

**[5]**: TODO

### Software usability criteria

| Feature \\ Application                | RNAStructViz       | Vienna             | R-chie             | VARNA              | RNAbows            | Forna |
| ------------------------------------- | ------------------ | ------------------ | ------------------ | ------------------ | ------------------ | ----- |
| Graphical user interface (GUI)        | :heavy_check_mark: | :wavy_dash:        | :x:                | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| Command line interface (CLI)          | :wavy_dash:        | :heavy_check_mark: | :heavy_check_mark: (standard R language CLI) | :x: | :x: | :question: |
| Web interface                         | :x:                | :x:                | :x:                | :x: | :heavy_check_mark: | :heavy_check_mark: |
| Multi-window interface                | :heavy_check_mark: | :x:                | :x:                | :wavy_dash: | :question: | :question: |
| API or external software interface?   | :x:                | :heavy_check_mark: | :heavy_check_mark: | :x: | :x: | :question: |
| Cohesive (single GUI for all features)| :heavy_check_mark: | :x:                | :boom:             | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| Can compare two structures at once    | :heavy_check_mark: | :x:                | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x: |
| Can compare three structures at once  | :heavy_check_mark: | :x:                | :question:         | :heavy_check_mark: | :x: | :x: |
| Can compare 4+ structures at once     | :x:                | :x:                | :question:         | :heavy_check_mark: | :x: | :x: | 
| Allows specialized colorings of structures?  | :wavy_dash:        | :question:         | :heavy_check_mark: | :heavy_check_mark: | :x: | :heavy_check_mark: |

### Support of standard text formats for secondary structures

| Feature \\ Application                | RNAStructViz       | Vienna             | R-chie             | VARNA              | RNAbows            | Forna |
| ------------------------------------- | ------------------ | ------------------ | ------------------ | ------------------ | ------------------ | ----- |
| Supports CT files                     | :heavy_check_mark: | :heavy_check_mark: | :x:                | :x:                | :wavy_dash: | :wavy_dash: |
| Supports FASTA files                  | :x: | :heavy_check_mark: | :x:                | :x:                | :x: | :x: |
| Supports DOT (Dot Bracket) files      | :wavy_dash:        | :heavy_check_mark: | :x:                | :x: (:heavy_minus_sign:) | :x: | :x: |
| Supports SEQ (Sequence) files         | :heavy_check_mark: | :question:         | :x:                | :x:                | :x: | :x: |
| Structure text file viewer included?  | :heavy_check_mark: | :x:                | :x:                | :x:                | :x: | :x: | 
| Requires specialized format to run?   | :x:                | :x:                | :heavy_check_mark: | :wavy_dash: (essentially DOT) | :heavy_check_mark: | :heavy_check_mark: |
| Ability to convert to other formats?  | :heavy_check_mark: | :x:                | :x:                | :x:                | :x: | :x: 
| Ability to edit sequence data?        | :x:                | :question:         | :x:                | :x:                | :heavy_check_mark: |  :heavy_check_mark: |

### Views available in the software and diagram type support

| Feature \\ Application                | RNAStructViz       | Vienna             | R-chie             | VARNA              | RNAbows            | Forna |
| ------------------------------------- | ------------------ | ------------------ | ------------------ | ------------------ | ------------------ | ----- |
| Ability to generate comparision stats | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:                | :heavy_check_mark: | :question: |
| Plots circular arc diagrams           | :heavy_check_mark: | :x:                | :heavy_check_mark: | :heavy_check_mark: | :x: | :x: |
| Plots labeled radial diagrams         | :heavy_check_mark: | :heavy_check_mark: | :x:                | :heavy_check_mark::heavy_plus_sign: | :x: | :heavy_check_mark: |
| Plots linear diagrams                 | :x:                | :heavy_check_mark: | :x:                | :x:                | :heavy_check_mark: | :question: |
| Other diagram types supported         | :x:                | :heavy_check_mark: | :x:                | :heavy_check_mark: | :heavy_check_mark: | :question: |
| Sequence alignment plots?             | :x:                | :question:         | :heavy_check_mark: | :x:                | :question: | :question: |

### Export formatting and saving of critical data

| Feature \\ Application                | RNAStructViz       | Vienna             | R-chie             | VARNA              | RNAbows            | Forna |
| ------------------------------------- | ------------------ | ------------------ | ------------------ | ------------------ | ------------------ | ----- |
| Ability to export stats               | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :x:                | :heavy_check_mark: | :x: |
| Stats export format(s)                | CSV (plaintext)    | :question: (text)  | As plot images     | N/A                | Plaintext          | N/A |
| Ability to export images              | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :wavy_dash:        | :heavy_check_mark: | :heavy_check_mark: |
| Image export format(s)                | PNG                | PS                 | PDF                | Screenshot images  | Screenshot         | Screenshot |
| Supports PDF or Postscript?           | :x:                | :heavy_check_mark: | :heavy_check_mark: | :x:                | :x:                | :question: |