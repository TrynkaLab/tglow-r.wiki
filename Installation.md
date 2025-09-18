# Installation from source

> NOTE: For Sanger farm22 users see instructions below


This will install the latest development version, we don't yet have a release, but for stability you can checkout a specific commit using the `ref` argument in `remotes::install_git()`

If you need to build some dependencies from source, make sure there is a BLAS/LAPACK, nlopt (nlopt), libxml2 (igraph) lib available if it isn't already, otherwise dependencies likely will not install. However this will depend heaviliy on your setup. Below is a minimal example using conda.

```
conda install -c conda-forge blas lapack nlopt libxml2
conda install R
```

Then launch R

```
install.packages("remotes")
remotes::install_git("https://github.com/TrynkaLab/tglow-r.git")
```
This unlocks all of the core functionality

#### Installing suggested packages

There are several suggested pacakges that enable additional functionality. These are outlined below.

##### ggrastr
To enable rasterization of plots with many points (this is fully optional, and plotting will work without it)
```
# Optional if installing ggrastr to enable rasterization of plots with many points
conda install -c conda-forge r-ragg 
```

Then launch R
```
install.packages("ggrastr")
```

##### EBImage and RBioFormats
These packages are required if you want to be able to retrieve example images of objects from .ome.tiff files
organized by /plate/row/col/field.ome.tiff (this is fully optional and the rest of the package will work without it)

```
# Optional if installing EBImage and RBioFormats to fetch example images
conda install -c conda-forge r-rcurl r-rjava fftw  
```

Then launch R
```
install.packages("BiocManager")
BiocManager::install("EBImage")
BiocManager::install("RBioFormats")
```

# Installing on Sanger farm22 - latest dev version
A version compatible with the tglow-r softpack module comes pre-installed in `/software/teamtrynka/installs/tglow-rlibs` and can be loaded as such. 


#### Option 1: Using pre-installed version (reccomended)
> NOTE: The version here changes often at the moment, so might not be the most stable.

``` 
module load HGI/softpack/groups/cell_activation_tc/tglow-r/10
```
Then launch R.
```
library(tglowr, lib="/software/teamtrynka/installs/tglow-rlibs")
```

#### Option 2: Installing into your personal library from git
Alternatively you can install if using R from the headnode or jammy64 directly through gitlab. This module should have all dependencies pre-installed.
```
module load HGI/softpack/groups/cell_activation_tc/tglow-r/10
```

Then launch R.
```
install.packages("remotes")
remotes::install_git("https://github.com/TrynkaLab/tglow-r.git")
```

#### Option 3: Installing from the sources directly
Alternatively you can also use the latest code from `/software/teamtrynka/installs/tglow-r-core` in combination with `devtools::document()` and `devtools::build()`.
This ensures you have the aboslute latest version of the code (which is both good and bad), the pre-installed version or the git version might lag behind a bit depending on the commit / build frequency.

```
module load HGI/softpack/groups/cell_activation_tc/tglow-r/10
```

Then launch R.
```
# Install the latest tglow R package in a library of your choiche
tmpdir <- "/path/to/install/dir"
path <- paste0(tmpdir, "/build-dir")
libdir <- paste0(tmpdir)

dir.create(path)
dir.create(libdir)

# Copy the package to a wirtable tempdir
file.copy(
    from = list.files("/software/teamtrynka/installs/tglow-r-core", full.names = TRUE),
    to = path, recursive = TRUE
)

# Build and document
devtools::document(pkg = path)
res <- devtools::build(pkg = path, path = path)

# Remove the old version, install the new version, restart R
remove.packages("tglowr", lib = libdir)
install.packages(res, lib = libdir)

system(paste0("chmod -R 770 ", libdir))

```

####  Option 5: On Sanger farm22 - Installing on Rstudio server - not reccomended (stop gap solution)
If using Rstudio server, the install can be a bit funky, and the following workarround works by copying the repo to a local temp, and building from there into a local tmp library inside the container. Alternatively you can ofcourse install into your personal library as well prior to launching Rstudio Sever and provide that in RStudio start, but this is a bit annoying for development, as you would need to re-start when re-installing.

> NOTE: Long term this is not reccomended as it produces overheads and can fill up /tmp in case of crashes. You can also consider installing into a /lustre folder as a very hacky solution that is more persistent

``` 
module load HGI/softpack/groups/cell_activation_tc/tglow-r/10
```

Then launch R.
The latest dev version is in `/software/teamtrynka/installs/tglow-r-core`
```
# Install the latest tglow R package in a tmpdir
tmpdir <- tempdir()
path   <- paste0(tmpdir, "/tglowr")
libdir <- paste0(tmpdir, "/rlibs-tglow")

dir.create(path)
dir.create(libdir)

# Copy the package to a wirtable tempdir
file.copy(from = list.files("/software/teamtrynka/installs/tglow-r-core", full.names = TRUE), 
          to = path, recursive = TRUE)

# Build and document
devtools::document(pkg=path)
res  <- devtools::build(pkg=path, path=path)

# Remove the old version, install the new version, restart R
remove.packages("tglowr", lib=libdir)
install.packages(res, lib=libdir)
```

You can then load the library using `library("tglowr", lib=paste0(tempdir(), "/rlibs-tglow"))` for as long as the session persists.
