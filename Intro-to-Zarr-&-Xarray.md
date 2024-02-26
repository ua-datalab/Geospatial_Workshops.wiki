<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/zarr_ai_image.webp" width=400>



## Zarr

[Zarr](https://zarr.readthedocs.io/en/stable/index.html) is a file format for storing 
multi-dimensional arrays that is optimized for large datasets in cloud computing environments. It is similar in concept to [Cloud Optimized Geotiffs](https://github.com/ua-datalab/Geospatial_Workshops/wiki/Cloud-Optimized-Geotiffs) and [Cloud Optimized Point Clouds](https://github.com/ua-datalab/Geospatial_Workshops/wiki/Cloud-Optimized-Point-Clouds), but for large multi-dimensional arrays. When stored in object cloud storage, portions of Zarr files (known as chunks) can be streamed into client applications like a jupyter notebook for analysis. This allows us to work with datasets without having to download them to our local computer. 

In the geopspatial world, Zarr format is an efficient way to store and share large array datasets. One example could be [hyperspectral imagery](https://en.wikipedia.org/wiki/Hyperspectral_imaging) where the X and Y dimensions represent geographic coordinates, and the 3rd dimension represents hundreds of spectral bands. 

<br/>

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/hyperspec_cube.png" width=400>

<br/>
<br/>

Another example for Zarr is meteorological or weather data across the geographic space. The X and Y dimensions could show the variable temperature, and the 3rd dimension could be time-steps (perhaps hundreds of them).

<br/>

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/data_cube.png" width=400>

<br/>

Zarr is like NetCDF-4 in capturing and expressing metadata and data, 
but it is more flexible than Parquet because it allows for chunking along any dimension. 
Zarr arrays function like NumPy arrays, but the data is divided into chunks and compressed. 
It provides similar functionality to HDF5 but with additional flexibility. Zarr offers 
powerful compression options, supports multiple data store backends, and can read/write 
NumPy arrays in parallel.

Here are some of the benefits of using Zarr:

* Efficient for large datasets
* Well-suited for cloud computing environments
* Chunked format
* Compressed format
* Hierarchical format
* Versioning support
* Portable format


[Zarr Tutorial](https://zarr.readthedocs.io/en/stable/tutorial.html)


## Introduction to Xarray

<p> <img src="https://docs.xarray.dev/en/v0.9.0/_images/dataset-diagram-logo.png" width=480/>

<p>

[Xarray](https://docs.xarray.dev/en/stable/) is the python library you use to work with Zarr format. Xarray is an open source project in [Python](https://en.wikipedia.org/wiki/Python_(programming_language)) that extends [Pandas](https://pandas.pydata.org/), to handle [multidimensional](https://en.wikipedia.org/wiki/Dimension) [data structures](https://en.wikipedia.org/wiki/Data_structure) that are used in the physical sciences. Xarray integrates labels in the form of dimensions, coordinates and attributes to multidimensional arrays.

## Introducing the _DataArray_ and _Dataset_

Xarray expands on the capabilities on [NumPy arrays](https://numpy.org/doc/stable/reference/arrays.html), providing a lot of streamlined data manipulation. It is similar in that respect to Pandas, but whereas Pandas excels at working with  [dataframes](https://pandas.pydata.org/pandas-docs/stable/reference/frame.html), Xarray is focused on N-dimensional arrays of data (i.e. grids). Its interface is based largely on the [netCDF data model](https://docs.unidata.ucar.edu/netcdf-c/current/netcdf_data_model.html) (variables, attributes, and dimensions), but it goes beyond the traditional netCDF interfaces to provide functionality similar to [netCDF-java’s Common Data Model (CDM)](https://docs.unidata.ucar.edu/netcdf-java/current/userguide/common_data_model_overview.html).

Xarrays have two core data structures:
* [DataArray](https://docs.xarray.dev/en/stable/generated/xarray.DataArray.html#xarray.DataArray), which is a N-dimensional array with labeled coordinates and dimensions. It is a N-dimenisonal generalization of a [Pandas.Series](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.Series.html#pandas.Series).
*  [Dataset](https://docs.xarray.dev/en/stable/generated/xarray.Dataset.html#xarray.Dataset), which is a multidimensional in-memory array database.


<img src="https://docs.xarray.dev/en/stable/_images/dataset-diagram.png" width=480>

<br/>
<br/>

## Example Xarray

The following is [Daymet](https://daymet.ornl.gov/) climate data from NASA. Daymet provides gridded (1 km x 1 km) estimates of daily weather data across North America. Variables include the following parameters: minimum temperature, maximum temperature, precipitation, shortwave radiation, vapor pressure, snow water equivalent, and day length.

Here is what the Daymet Zarr data looks like when queried using Xarray. 
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/zarr_metadata.png" width=600>

<br/>
<br/>
Here is what a single variable (precipitation) looks like.

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/chunked_xarray.png" width=400>


## Juypter Notebook Example

[![Open Colab Notebook](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ua-datalab/Geospatial_Workshops/blob/main/notebooks/zarr_xarray.ipynb)



## Data structures

### DataArray

[xarray.DataArray](https://docs.xarray.dev/en/stable/generated/xarray.DataArray.html#xarray.DataArray) is xarray’s implementation of a labeled, multi-dimensional array. It has several key properties:

* **values**: a numpy.ndarray holding the array’s values
* **dims**: dimension names for each axis (e.g., ('x', 'y', 'z'))
* **coords**: a dict-like container of arrays (coordinates) that label each point (e.g., 1-dimensional arrays of numbers, datetime objects or strings)
* **attrs**: dict to hold arbitrary metadata (attributes)

Xarray uses dims and coords to enable its core metadata aware operations. Dimensions provide names that xarray uses instead of the axis argument found in many numpy functions. Coordinates enable fast label based indexing and alignment, building on the functionality of the index found on a pandas DataFrame or Series.

<img src="https://docs.xarray.dev/en/stable/_images/dataset-diagram.png" width=480>

DataArray objects also can have a name and can hold arbitrary metadata in the form of their attrs property. Names and attributes are strictly for users and user-written code: xarray makes no attempt to interpret them, and propagates them only in unambiguous cases.



### Xarray installation and dependencies.

**For netDCF and IO**: There is a set of optional dependencies when installing Xarray:
* [netCDF4](https://github.com/Unidata/netcdf4-python) if reading/writing netCDF files with Xarray.
* [scipy](https://scipy.org/), used reading/writing netCDF3.

<!-- * [zarr](https://zarr.readthedocs.io/en/stable/) for chunked, compressed, N-dimensional arrays.
*   [rasterio](https://github.com/rasterio/rasterio) for reading and writing geospatial raster datasets. -->

**For accelerating Xarray**:
* [scipy](https://scipy.org/) for enabling interpolation features for xarray objects.
* [bottleneck](https://github.com/pydata/bottleneck) fast NumPy functions for xarray.

**For parallel computing**:
* [dask.array](https://docs.dask.org/en/stable/) for parallel computing in Python.

***

## References

* [Xarray Documentation](https://docs.xarray.dev/en/stable/index.html).
* [Xarray Tutorial](https://tutorial.xarray.dev/intro.html)
* [Xarray User Guide](https://docs.xarray.dev/en/stable/user-guide/index.html)
* [Xarray API Reference](https://docs.xarray.dev/en/stable/api.html)
* [Xarray](https://foundations.projectpythia.org/core/xarray.html). Project Pythia.
* [Introduction to Python - ARGO float data](https://datalab.marine.rutgers.edu/2020/11/introduction-to-python-argo-float-data/). Ocean Data Labs. Rutgers University.

<!-- Move this to different file
* [Xarray-spatial Documentation](https://xarray-spatial.org)
* [Zarr Documentation](https://zarr.readthedocs.io/en/stable/tutorial.html)
-->

***


