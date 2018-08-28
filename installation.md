### Prerequisites (to build from bare metal)
* node and npm
* make
* webpack
* the R packages listed below

### Prerequisite R packages (to build the cyjShiny widget - from the package's previously bundled js, html and css)
* The cyjShiny package source
* jsonlite
* htmlwidgets
* shiny

### To use
* git clone https://github.com/paul-shannon/cyjShiny.git
* cd cyjShiny
* R CMD INSTALL .
* cd inst/unitTests
* start R
* source("tinyApp.R")
* app