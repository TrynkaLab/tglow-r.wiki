# Introduction to tglow object structure

The tglow package is modelled after Seurat, so users familiar with Seurat should find a broadly similar workflow. There is however a couple of  differences. In TglowDatasets image level data (plate, well, number of cells etc) and object level data are kept seperate (cell size, cell stain intensties etc.). This avoids having to store redundant data which is problematic for millions of cells. A full description of the TglowDataset can be found below, but in brief:

## TglowDataset
- @assays: list of TglowAssay's, stores feature level information, rows are objects, columns are features
- @meta: data.frame storing cell level metadata (id's, clusterings etc.)
- @image.meta: data.frame storing image level metadata (conditions, drugs, donors, well ids etc.)
- @image.data: TglowAssay for storing raw image features
- @object.ids: Character vector with the id's of the objects
- @image.ids: Charachter vector with the images each object comes from
- @reduction: List to store reductions (PCA, UMAP etc)

Similar to Seurat, data is stored in 'assays' of class TglowAssay. This allows to have different sets of features for the same set of cells, keeping metadata always in sync between them.

## TglowAssay

- @data: stores "unaltered" featuers
- @scale.data: stores features with mean 0, variance 1
- @features: stores data.frame with feature level metadata (stain type, name, transformations)

The data and scale data are stored as TglowMatrix objects. This is a simple wrapper arround `base::matrix()` to allow the use of `$` to access features. This can be very helpfull for exploratory data analysis in Rstudio as you can auto-complete feature names on the fly, without having to remember their exact names.

TglowAssays are always numeric matrices, they cannot store factors, chracters etc. This type of data should go on the @meta slot, which is a dataframe which can store metadata

## Metadata in TglowDataset

Metadata can be stored in two places:
- @meta: cell level metadata
- @image.meta: image level metadata

Data that is linked to an image, like timepoint, well, plate, drug treatment should be stored in @image.meta, as this avoids having to replicate these data for every cell that exisits in the image.

Images and cells are linked together by the @image.ids slot, which stores the rowname of the image for each object. The ids for each cell are found in @object.ids

### FeatureMap
High content imaging data is often associated with grouping positional information. There is no strict object to store information for plate/row/col/field/x/y/z postition to keep the package flexible between different feature analysis approaches (Cellprofiler, skimage, DINO, SubCell). Instead the @feature.map slot stores where to find this information. For example, for CellProfiler features, a feature.map might look like this:

```
# Set feature map
tglow@feature.map       <- TglowFeatureMap()
tglow@feature.map@x     <- TglowFeatureLocation("cell_AreaShape_Center_X", assay="raw", slot="data")
tglow@feature.map@y     <- TglowFeatureLocation("cell_AreaShape_Center_Y", assay="raw", slot="data")
tglow@feature.map@well  <- TglowFeatureLocation("Metadata_well")
tglow@feature.map@plate <- TglowFeatureLocation("Metadata_plate")
tglow@feature.map@field <- TglowFeatureLocation("Metadata_field")
```

This tells the object that the cells X and Y position can be found in the 'raw' assay's 'data' slot in the feature 'cell_AreaShape_Center_X'. The well/plate/field information is image level metadata, so is not stored in any assay, in which case assay and slot can be left blank, it will figure out automatically where to fetch the metadata from. 


# Full TglowDataset structure in detail

Data is organized into a TglowDataset object, which stores image level metadata seperate from the features. Features are stored in a slot called assays, which have the class TglowAssay. These are structurally similar to Seurat Assays. TglowAssay objects store the numeric cell-feature level data. Any other cell level metadata not relevant for describing biology, such as object IDs or absolute locations of a cell bounding box, should be stored on the @meta slot. 

A single TglowDataset will always have the same objects across its assays, but assays can differ in features, making it easy to subset qc and manipulate featuresets on the same object. To subset on the image or object level, TglowDatasets can be sliced and subsetted in various ways. More details on that below.

The object structure is as follows

*TglowDataset*
- @assays: list of TglowAssay's
  - TglowAssay: stores feature level information, rows are objects, columns are features
    - @data: Matrix with object level features
    - @scale.data: Scaled version of @data (usually mean 0 variance 1, but other options are available)
    - @features: data frame storing feature metadata
- @meta: data.frame storing cell level metadata (id's, clusterings etc.)
- @image.meta: data.frame storing image level metadata (conditions, drugs, donors, well ids etc.)
- @image.data: TglowAssay for storing raw image features
- @image.data.trans: TglowAssay for storing BoxCox transformed image features
- @image.data.norm: TglowAssay for storing normalized image features
- @object.ids: Character vector with the id's of the objects
- @image.ids: Charachter vector with the images each object comes from
- @reduction: List to store reductions
  - TglowReduction: Stores PCA/UMAP in a semi standardized format
    - @x: Matrix with reduction coordinates, rows are objects, columns are dimensions
    - @sdev: SD of the components
    - @sdev_total: Total standard deviations
    - @object: Flexible slot for storing PCA/UMAP output objects should that be needed
- @graph: Slot for storing the kNN graph, currently not formalized
- @active.assay: Name of an active assay, (currently not in use)
- @feature.map: Stores information of where to find the plate, well, field, x position, y position, z position
