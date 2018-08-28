### Prerequisites (to build from bare metal)
* node and npm
* make
* webpack
* the R packages listed below
* get js code via npm, run webpack, build R:   

### Prerequisite R packages (to build the cyjShiny widget - from the package's previously bundled js, html and css)
* The cyjShiny package source
* jsonlite
* htmlwidgets
* shiny

### To install and run demo (without fresh build of javascript code)
1. git clone https://github.com/paul-shannon/cyjShiny.git
2. cd cyjShiny
3. R CMD INSTALL .   (note that "." indicates "current directory")
4. cd inst/unitTests
5. start R
6. source("tinyApp.R")
7. app

### To build the cyjShiny package and widget **with** using fresh javascript libraries bundle:
Execute all the steps listed above, but substitute at step 3:
* make

