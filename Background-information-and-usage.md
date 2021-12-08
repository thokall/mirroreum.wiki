# MFÖ rstudio server
This server is for users at MFÖ that wants to use Rstudio on a server. The server is running on a server within NRMs network and not open for any traffic outside this network (Hence can only be reached from NRM or if logged in on VPN). Only registered users can access the rstudio-server. If you are an employee at MFÖ and wants an account make a pull request stating with your name and you will be get an email with login information within 24h. If you have not recieved any such a mail after 24h contact Thomas Källman (MFÖ) or Ingimar Erlingsson (BIO).

## First login
Once you have an account make sure you are either on VPN or on the local network and point your webbrowser to 172.16.0.XXX:8787. 


Your username is the same as you username at NRM and password information is found in the email confirming your account. Please change your password at first login.



## Making your favorite R library available
If you need a library that is not available on the server you can install it the "normal" way using
`install.packages("package_name")`. This will install the package for only your user and will hence not be persistent over R updates. If the package is used by more than one person and/or you want the package to be part of the base install on the server. Create a pull request on this repo and we will add the package to the docker image that is the base of the server and will be accessible to all users and persist over updates (as long as the actual package is also part of the new version of R).

Currently the following packages are part of the install

```
Packages in library ‘/usr/local/lib/R/site-library’:

abind                                          Combine Multidimensional Arrays
ade4                                           Analysis of Ecological Data: Exploratory and Euclidean Methods in Environmental Sciences
ALA4R                                          Atlas of Living Australia (ALA) Data and Resources in R
anytime                                        Anything to 'POSIXct' or 'Date' Converter
ape                                            Analyses of Phylogenetics and Evolution
arrow                                          Integration to 'Apache' 'Arrow'
AsioHeaders                                    'Asio' C++ Header Files
askpass                                        Safe Password Entry for R, Git, and SSH
assertthat                                     Easy Pre and Post Assertions
auth0                                          Secure Authentication in Shiny with Auth0
backports                                      Reimplementations of Functions Introduced Since R-3.0.0
base64enc                                      Tools for base64 encoding
BH                                             Boost C++ Header Files
binman                                         A Binary Download Manager
BiocManager                                    Access the Bioconductor Project Package Repository
BiocVersion                                    Set the appropriate version of Bioconductor packages
BIRDS                                          Biodiversity Information Review and Decision Support
bit                                            Classes and Methods for Fast Memory-Efficient Boolean Selections
bit64                                          A S3 Class for Vectors of 64bit Integers
bitops                                         Bitwise Operations
blob                                           A Simple S3 Class for Representing Vectors of Binary Data ('BLOBS')
blogdown                                       Create Blogs and Websites with R Markdown
bold                                           Interface to Bold Systems API
bookdown                                       Authoring Books and Technical Documents with R Markdown
brew                                           Templating Framework for Report Generation
brio                                           Basic R Input Output
broom                                          Convert Statistical Objects into Tidy Tibbles
bslib                                          Custom 'Bootstrap' 'Sass' Themes for 'shiny' and 'rmarkdown'
cachem                                         Cache R Objects with Automatic Pruning
callr                                          Call R from R
caTools                                        Tools: Moving Window Statistics, GIF, Base64, ROC AUC, etc
cellranger                                     Translate Spreadsheet Cell Ranges to Rows and Columns
classInt                                       Choose Univariate Class Intervals
cli                                            Helpers for Developing Command Line Interfaces
clipr                                          Read and Write from the System Clipboard
clusterGeneration                              Random Cluster Generation (with Specified Degree of Separation)
coda                                           Output Analysis and Diagnostics for MCMC
coin                                           Conditional Inference Procedures in a Permutation Test Framework
colorspace                                     A Toolbox for Manipulating and Assessing Colors and Palettes
combinat                                       combinatorics utilities
commonmark                                     High Performance CommonMark and Github Markdown Rendering in R
CompQuadForm                                   Distribution Function of Quadratic Forms in Normal Variables
conditionz                                     Control How Many Times Conditions are Thrown
configr                                        An Implementation of Parsing and Writing Configuration File (JSON/INI/YAML/TOML)
CoordinateCleaner                              Automated Cleaning of Occurrence Records from Biological Collections
covr                                           Test Coverage for Packages
cowplot                                        Streamlined Plot Theme and Plot Annotations for 'ggplot2'
cpp11                                          A C++11 Interface for R's C Interface
crayon                                         Colored Terminal Output
credentials                                    Tools for Managing SSH and Git Credentials
crosstalk                                      Inter-Widget Interactivity for HTML Widgets
crul                                           HTTP Client
curl                                           A Modern and Flexible Web Client for R
data.table                                     Extension of `data.frame`
DBI                                            R Database Interface
dbplyr                                         A 'dplyr' Back End for Databases
dbscan                                         Density Based Clustering of Applications with Noise (DBSCAN) and Related Algorithms
debugme                                        Debug R Packages
deldir                                         Delaunay Triangulation and Dirichlet (Voronoi) Tessellation
DEoptimR                                       Differential Evolution Optimization in Pure R
desc                                           Manipulate DESCRIPTION Files
deSolve                                        Solvers for Initial Value Problems of Differential Equations ('ODE', 'DAE', 'DDE')
devtools                                       Tools to Make Developing R Packages Easier
dichromat                                      Color Schemes for Dichromats
diffobj                                        Diffs for R Objects
digest                                         Create Compact Hash Digests of R Objects
docopt                                         Command-Line Interface Specification Language
dotCall64                                      Enhanced Foreign Function Interface Supporting Long Vectors
downlit                                        Syntax Highlighting and Automatic Linking
dplyr                                          A Grammar of Data Manipulation
DT                                             A Wrapper of the JavaScript Library 'DataTables'
dtplyr                                         Data Table Back-End for 'dplyr'
e1071                                          Misc Functions of the Department of Statistics, Probability Theory Group (Formerly: E1071), TU
                                               Wien
ellipsis                                       Tools for Working with ...
evaluate                                       Parsing and Evaluation Tools that Provide More Details than the Default
expm                                           Matrix Exponential, Log, 'etc'
fansi                                          ANSI Control Sequence Aware String Functions
farver                                         High Performance Colour Space Manipulation
fastmap                                        Fast Data Structures
fastmatch                                      Fast match() function
fields                                         Tools for Spatial Data
flexdashboard                                  R Markdown Format for Flexible Dashboards
FNN                                            Fast Nearest Neighbor Search Algorithms and Applications
forcats                                        Tools for Working with Categorical Variables (Factors)
foreach                                        Provides Foreach Looping Construct
fs                                             Cross-Platform File System Operations Based on 'libuv'
fst                                            Lightning Fast Serialization of Data Frames
future                                         Unified Parallel and Distributed Processing in R for Everyone
galah                                          Atlas of Living Australia (ALA) Data and Resources in R
gargle                                         Utilities for Working with Google APIs
gdata                                          Various R Programming Tools for Data Manipulation
geiger                                         Analysis of Evolutionary Diversification
generics                                       Common S3 Generics not Provided by Base R Methods Related to Model Fitting
geometry                                       Mesh Generation and Surface Tessellation
geoR                                           Analysis of Geostatistical Data
geosphere                                      Spherical Trigonometry
gert                                           Simple Git Client for R
ggplot2                                        Create Elegant Data Visualisations Using the Grammar of Graphics
ggthemes                                       Extra Themes, Scales and Geoms for 'ggplot2'
gh                                             'GitHub' 'API'
gistr                                          Work with 'GitHub' 'Gists'
gitcreds                                       Query 'git' Credentials from 'R'
globals                                        Identify Global Objects in R Expressions
glue                                           Interpreted String Literals
gmodels                                        Various R Programming Tools for Model Fitting
goftest                                        Classical Goodness-of-Fit Tests for Univariate Distributions
googledrive                                    An Interface to Google Drive
googlesheets4                                  Access Google Sheets using the Sheets API V4
gridExtra                                      Miscellaneous Functions for "Grid" Graphics
gstat                                          Spatial and Spatio-Temporal Geostatistical Modelling, Prediction and Simulation
gtable                                         Arrange 'Grobs' in Tables
gtools                                         Various R Programming Tools
haven                                          Import and Export 'SPSS', 'Stata' and 'SAS' Files
hdf5r                                          Interface to the 'HDF5' Binary Data Format
HDInterval                                     Highest (Posterior) Density Intervals
highr                                          Syntax Highlighting for R Source Code
hms                                            Pretty Time of Day
htmltools                                      Tools for HTML
htmlwidgets                                    HTML Widgets for R
httpcode                                       'HTTP' Status Code Helper
httpuv                                         HTTP and WebSocket Server Library
httr                                           Tools for Working with URLs and HTTP
ids                                            Generate Random Identifiers
igraph                                         Network Analysis and Visualization
ini                                            Read and Write '.ini' Files
intervals                                      Tools for Working with Points and Intervals
isoband                                        Generate Isolines and Isobands from Regularly Spaced Elevation Grids
iterators                                      Provides Iterator Construct
jose                                           JavaScript Object Signing and Encryption
jpeg                                           Read and write JPEG images
jquerylib                                      Obtain 'jQuery' as an HTML Dependency Object
jsonlite                                       A Simple and Robust JSON Parser and Generator for R
knitr                                          A General-Purpose Package for Dynamic Report Generation in R
labeling                                       Axis Labeling
Lahman                                         Sean 'Lahman' Baseball Database
later                                          Utilities for Scheduling Functions to Execute Later with Event Loops
lazyeval                                       Lazy (Non-Standard) Evaluation
leafem                                         'leaflet' Extensions for 'mapview'
leaflet                                        Create Interactive Web Maps with the JavaScript 'Leaflet' Library
leaflet.extras                                 Extra Functionality for 'leaflet' Package
leaflet.providers                              Leaflet Providers
leafpm                                         Leaflet Map Plugin for Drawing and Editing
leafpop                                        Include Tables, Images and Graphs in Leaflet Pop-Ups
leafsync                                       Small Multiples for Leaflet Web Maps
LearnBayes                                     Functions for Learning Bayesian Inference
libcoin                                        Linear Test Statistics for Permutation Inference
lidR                                           Airborne LiDAR Data Manipulation and Visualization for Forestry Applications
lifecycle                                      Manage the Life Cycle of your Package Functions
linprog                                        Linear Programming / Optimization
listenv                                        Environments Behaving (Almost) as Lists
littler                                        R at the Command-Line via 'r'
lpSolve                                        Interface to 'Lp_solve' v. 5.5 to Solve Linear/Integer Programs
lubridate                                      Make Dealing with Dates a Little Easier
lwgeom                                         Bindings to Selected 'liblwgeom' Functions for Simple Features
magic                                          Create and Investigate Magic Squares
magrittr                                       A Forward-Pipe Operator for R
manipulateWidget                               Add Even More Interactivity to Interactive Charts
mapdata                                        Extra Map Databases
mapedit                                        Interactive Editing of Spatial Data in R
mapproj                                        Map Projections
mapr                                           Visualize Species Occurrence Data
maps                                           Draw Geographical Maps
maptools                                       Tools for Handling Spatial Objects
mapview                                        Interactive Viewing of Spatial Data in R
markdown                                       Render Markdown with the C Library 'Sundown'
matrixStats                                    Functions that Apply to Rows and Columns of Matrices (and to Vectors)
mcmcOutput                                     Functions to Store, Manipulate and Display Markov Chain Monte Carlo (MCMC) Output
memoise                                        Memoisation of Functions
mime                                           Map Filenames to MIME Types
miniUI                                         Shiny UI Widgets for Small Screens
mnormt                                         The Multivariate Normal and t Distributions, and Their Truncated Versions
mockery                                        Mocking Library for R
modelr                                         Modelling Functions that Work with the Pipe
modeltools                                     Tools and Classes for Statistical Models
multcomp                                       Simultaneous Inference in General Parametric Models
munsell                                        Utilities for Using Munsell Colours
mvtnorm                                        Multivariate Normal and t Distributions
natserv                                        'NatureServe' Interface
ncbit                                          retrieve and build NBCI taxonomic data
ncdf4                                          Interface to Unidata netCDF (Version 4 or Earlier) Format Data Files
ncf                                            Spatial Covariance Functions
ncmeta                                         Straightforward 'NetCDF' Metadata
networkD3                                      D3 JavaScript Network Graphs from R
numDeriv                                       Accurate Numerical Derivatives
nycflights13                                   Flights that Departed NYC in 2013
oai                                            General Purpose 'Oai-PMH' Services Client
openssl                                        Toolkit for Encryption, Signatures and Certificates Based on OpenSSL
oz                                             Plot the Australian Coastline and States
ozmaps                                         Australia Maps
packrat                                        A Dependency Management System for Projects and their R Package Dependencies
parallelly                                     Enhancing the 'parallel' Package
parsedate                                      Recognize and Parse Dates in Various Formats, Including All ISO 8601 Formats
permute                                        Functions for Generating Restricted Permutations of Data
phangorn                                       Phylogenetic Reconstruction and Analysis
phytools                                       Phylogenetic Tools for Comparative Biology (and Other Things)
picante                                        Integrating Phylogenies and Ecology
pillar                                         Coloured Formatting for Columns
pingr                                          Check if a Remote Computer is Up
pixmap                                         Bitmap Images / Pixel Maps
pkgbuild                                       Find Tools Needed to Build R Packages
pkgconfig                                      Private Configuration for 'R' Packages
pkgdown                                        Make Static HTML Documentation for a Package
pkgload                                        Simulate Package Installation and Attach
plogr                                          The 'plog' C++ Logging Library
plotly                                         Create Interactive Web Graphics via 'plotly.js'
plotrix                                        Various Plotting Functions
plumber                                        An API Generator for R
plyr                                           Tools for Splitting, Applying and Combining Data
png                                            Read and write PNG images
polyclip                                       Polygon Clipping
praise                                         Praise Users
prettyunits                                    Pretty, Human Readable Formatting of Quantities
processx                                       Execute and Control System Processes
progress                                       Terminal Progress Bars
proj4                                          A simple interface to the PROJ.4 cartographic projections library
promises                                       Abstractions for Promise-Based Asynchronous Programming
proxy                                          Distance and Similarity Measures
ps                                             List, Query, Manipulate System Processes
purrr                                          Functional Programming Tools
qpdf                                           Split, Combine and Compress PDF Files
quadprog                                       Functions to Solve Quadratic Programming Problems
R6                                             Encapsulated Classes with Reference Semantics
ragg                                           Graphic Devices Based on AGG
RandomFields                                   Simulation and Analysis of Random Fields
RandomFieldsUtils                              Utilities for the Simulation and Analysis of Random Fields
rappdirs                                       Application Directories: Determine Where to Save Data, Caches, and Logs
raster                                         Geographic Data Analysis and Modeling
rbison                                         Interface to the 'USGS' 'BISON' API
rcmdcheck                                      Run 'R CMD check' from 'R' and Capture Results
RColorBrewer                                   ColorBrewer Palettes
Rcpp                                           Seamless R and C++ Integration
RcppArmadillo                                  'Rcpp' Integration for the 'Armadillo' Templated Linear Algebra Library
RcppProgress                                   An Interruptible Progress Bar with OpenMP Support for C++ in R Packages
RcppTOML                                       'Rcpp' Bindings to Parser for Tom's Obvious Markup Language
RCSF                                           Airborne LiDAR Filtering Method Based on Cloth Simulation
RCurl                                          General Network (HTTP/FTP/...) Client Interface for R
readr                                          Read Rectangular Text Data
readxl                                         Read Excel Files
rebird                                         R Client for the eBird Database of Bird Observations
redland                                        RDF Library Bindings in R
rematch                                        Match Regular Expressions with a Nicer 'API'
rematch2                                       Tidy Output from Regular Expression Matching
remotes                                        R Package Installation from Remote Repositories, Including 'GitHub'
rentrez                                        'Entrez' in R
reprex                                         Prepare Reproducible Example Code via the Clipboard
reshape                                        Flexibly Reshape Data
reticulate                                     Interface to 'Python'
rex                                            Friendly Regular Expressions
rgbif                                          Interface to the Global 'Biodiversity' Information Facility API
rgdal                                          Bindings for the 'Geospatial' Data Abstraction Library
rgeos                                          Interface to Geometry Engine - Open Source ('GEOS')
rgl                                            3D Visualization Using OpenGL
rhdf5                                          R Interface to HDF5
rhdf5filters                                   HDF5 Compression Filters
Rhdf5lib                                       hdf5 library as an R package
ridigbio                                       Interface to the iDigBio Data API
ritis                                          Integrated Taxonomic Information System Client
rJava                                          Low-Level R to Java Interface
rlang                                          Functions for Base Types and Core R and 'Tidyverse' Features
rlas                                           Read and Write 'las' and 'laz' Binary File Formats Used for Remote Sensing Data
RMariaDB                                       Database Interface and 'MariaDB' Driver
rmarkdown                                      Dynamic Documents for R
rmdshower                                      'R' 'Markdown' Format for 'shower' Presentations
rnaturalearth                                  World Map Data from Natural Earth
rnaturalearthdata                              World Vector Map Data from Natural Earth Used in 'rnaturalearth'
rncl                                           An Interface to the Nexus Class Library
RNetCDF                                        Interface to 'NetCDF' Datasets
robustbase                                     Basic Robust Statistics
rotl                                           Interface to the 'Open Tree of Life' API
roxygen2                                       In-Line Documentation for R
RPostgres                                      'Rcpp' Interface to 'PostgreSQL'
rprojroot                                      Finding Files in Project Subdirectories
rredlist                                       'IUCN' Red List Client
rsconnect                                      Deployment Interface for R Markdown Documents and Shiny Applications
RSelenium                                      R Bindings for 'Selenium WebDriver'
RSQLite                                        'SQLite' Interface for R
rstudioapi                                     Safely Access the RStudio API
rticles                                        Article Formats for R Markdown
rversions                                      Query 'R' Versions, Including 'r-release' and 'r-oldrel'
rvertnet                                       Search 'Vertnet', a 'Database' of Vertebrate Specimen Records
rvest                                          Easily Harvest (Scrape) Web Pages
rworldmap                                      Mapping Global Data
sampbias                                       Evaluating Geographic Sampling Bias in Biological Collections
sandwich                                       Robust Covariance Matrix Estimators
sass                                           Syntactically Awesome Style Sheets ('Sass')
satellite                                      Handling and Manipulating Remote Sensing Data
SBDI4R                                         Swedish Biodiversity Data Infrastructure Data and Resources in R
scales                                         Scale Functions for Visualization
scatterplot3d                                  3D Scatter Plot
sealr                                          Authenction strategies for plumber
segmented                                      Regression Models with Break-Points / Change-Points Estimation
selectr                                        Translate CSS Selectors to XPath Expressions
semver                                         'Semantic Versioning V2.0.0' Parser
seqinr                                         Biological Sequences Retrieval and Analysis
servr                                          A Simple HTTP Server to Serve Static Files or Dynamic Documents
sessioninfo                                    R Session Information
sf                                             Simple Features for R
shiny                                          Web Application Framework for R
shinydashboard                                 Create Dashboards with 'Shiny'
shinyjs                                        Easily Improve the User Experience of Your Shiny Apps in Seconds
shinyloadtest                                  Load Test Shiny Applications
shinytest                                      Test Shiny Apps
shotGroups                                     Analyze Shot Group Data
showimage                                      Show an Image on an 'R' Graphics Device
sodium                                         A Modern and Easy-to-Use Crypto Library
solrium                                        General Purpose R Interface to 'Solr'
sourcetools                                    Tools for Reading, Tokenizing and Parsing R Code
sp                                             Classes and Methods for Spatial Data
spacetime                                      Classes and Methods for Spatio-Temporal Data
spam                                           SPArse Matrix
spatialreg                                     Spatial Regression Analysis
spatstat                                       Spatial Point Pattern Analysis, Model-Fitting, Simulation, Tests
spatstat.core                                  Core Functionality of the 'spatstat' Family
spatstat.data                                  Datasets for 'spatstat' Family
spatstat.geom                                  Geometrical Functionality of the 'spatstat' Family
spatstat.linnet                                Linear Networks Functionality of the 'spatstat' Family
spatstat.sparse                                Sparse Three-Dimensional Arrays and Linear Algebra Utilities
spatstat.utils                                 Utility Functions for 'spatstat'
spData                                         Datasets for Spatial Analysis
spdep                                          Spatial Dependence: Weighting Schemes, Statistics
speciesgeocodeR                                Prepare Species Distributions for the Use in Phylogenetic Analyses
splancs                                        Spatial and Space-Time Point Pattern Analysis
spocc                                          Interface to Species Occurrence Data Sources
stars                                          Spatiotemporal Arrays, Raster and Vector Data Cubes
stringi                                        Character String Processing Facilities
stringr                                        Simple, Consistent Wrappers for Common String Operations
subplex                                        Unconstrained Optimization using the Subplex Algorithm
svglite                                        An 'SVG' Graphics Device
swagger                                        Dynamically Generates Documentation from a 'Swagger' Compliant API
swirl                                          Learn R, in R
sys                                            Powerful and Reliable Tools for Running System Commands in R
systemfonts                                    System Native Font Finding
taxize                                         Taxonomic Information from Around the Web
tensor                                         Tensor product of arrays
terra                                          Spatial Data Analysis
testit                                         A Simple Package for Testing R Packages
testthat                                       Unit Testing for R
textshaping                                    Bindings to the 'HarfBuzz' and 'Fribidi' Libraries for Text Shaping
TH.data                                        TH's Data Archive
tibble                                         Simple Data Frames
tidync                                         A Tidy Approach to 'NetCDF' Data Exploration and Extraction
tidyr                                          Tidy Messy Data
tidyselect                                     Select from a Set of Strings
tidyverse                                      Easily Install and Load the 'Tidyverse'
tinytex                                        Helper Functions to Install and Maintain TeX Live, and Compile LaTeX Documents
tmap                                           Thematic Maps
tmaptools                                      Thematic Map Tools
tmvnsim                                        Truncated Multivariate Normal Simulation
triebeard                                      'Radix' Trees in 'Rcpp'
truncnorm                                      Truncated Normal Distribution
tsibble                                        Tidy Temporal Data Frames and Tools
tufte                                          Tufte's Styles for R Markdown Documents
units                                          Measurement Units for R Vectors
urltools                                       Vectorised Tools for URL Handling and Parsing
usethis                                        Automate Package and Project Setup
utf8                                           Unicode Text Processing
uuid                                           Tools for Generating and Handling of UUIDs
vctrs                                          Vector Helpers
vegan                                          Community Ecology Package
viridis                                        Colorblind-Friendly Color Maps for R
viridisLite                                    Colorblind-Friendly Color Maps (Lite Version)
visNetwork                                     Network Visualization using 'vis.js' Library
vroom                                          Read and Write Rectangular Text Data Quickly
waldo                                          Find Differences Between R Objects
wdman                                          'Webdriver'/'Selenium' Binary Manager
webdriver                                      'WebDriver' Client for 'PhantomJS'
webshot                                        Take Screenshots of Web Pages
websocket                                      'WebSocket' Client Library
webutils                                       Utility Functions for Developing Web Applications
wellknown                                      Convert Between 'WKT' and 'GeoJSON'
wesanderson                                    A Wes Anderson Palette Generator
whisker                                        {{mustache}} for R, Logicless Templating
whoami                                         Username, Full Name, Email Address, 'GitHub' Username of the Current User
widgetframe                                    'Htmlwidgets' in Responsive 'iframes'
WikidataR                                      API Client Library for 'Wikidata'
WikipediR                                      A MediaWiki API Wrapper
wikitaxa                                       Taxonomic Information from 'Wikipedia'
wiqid                                          Quick and Dirty Estimates for Wildlife Populations
withr                                          Run Code 'With' Temporarily Modified Global State
wk                                             Lightweight Well-Known Geometry Parsing
worrms                                         World Register of Marine Species (WoRMS) Client
xaringan                                       Presentation Ninja
xfun                                           Supporting Functions for Packages Maintained by 'Yihui Xie'
XML                                            Tools for Parsing and Generating XML Within R and S-Plus
xml2                                           Parse XML
xopen                                          Open System Files, 'URLs', Anything
xtable                                         Export Tables to LaTeX or HTML
xts                                            eXtensible Time Series
yaml                                           Methods to Convert R Data to YAML and Back
zip                                            Cross-Platform 'zip' Compression
zoo                                            S3 Infrastructure for Regular and Irregular Time Series (Z's Ordered Observations)

Packages in library ‘/usr/local/lib/R/library’:

base                                           The R Base Package
boot                                           Bootstrap Functions (Originally by Angelo Canty for S)
class                                          Functions for Classification
cluster                                        "Finding Groups in Data": Cluster Analysis Extended Rousseeuw et al.
codetools                                      Code Analysis Tools for R
compiler                                       The R Compiler Package
datasets                                       The R Datasets Package
foreign                                        Read Data Stored by 'Minitab', 'S', 'SAS', 'SPSS', 'Stata', 'Systat', 'Weka', 'dBase', ...
graphics                                       The R Graphics Package
grDevices                                      The R Graphics Devices and Support for Colours and Fonts
grid                                           The Grid Graphics Package
KernSmooth                                     Functions for Kernel Smoothing Supporting Wand & Jones (1995)
lattice                                        Trellis Graphics for R
MASS                                           Support Functions and Datasets for Venables and Ripley's MASS
Matrix                                         Sparse and Dense Matrix Classes and Methods
methods                                        Formal Methods and Classes
mgcv                                           Mixed GAM Computation Vehicle with Automatic Smoothness Estimation
nlme                                           Linear and Nonlinear Mixed Effects Models
nnet                                           Feed-Forward Neural Networks and Multinomial Log-Linear Models
parallel                                       Support for Parallel computation in R
rpart                                          Recursive Partitioning and Regression Trees
spatial                                        Functions for Kriging and Point Pattern Analysis
splines                                        Regression Spline Functions and Classes
stats                                          The R Stats Package
stats4                                         Statistical Functions using S4 Classes
survival                                       Survival Analysis
tcltk                                          Tcl/Tk Interface
tools                                          Tools for Package Development
utils                                          The R Utils Package
```

## 

