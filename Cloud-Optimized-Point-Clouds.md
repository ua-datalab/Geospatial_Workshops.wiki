
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/lidar_tree%20(1).png" width=300>

<br/>

### Watch a Recording of the Workshop

<a href="https://www.youtube.com/watch?v=pS_gD_k4Fzs&t=78s">
    <img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/point_cloud_youtube.png" alt="Example Image" width="400" height="250"/>
</a>

<br/>
<br/>

## Geospatial Point Clouds

Point clouds are 3D representations of the world created through [photogrammetry](https://www.youtube.com/watch?v=Blr3suSQt-Q) or [LiDAR](https://www.youtube.com/watch?v=H2-Yp30TGk4) scanning. Point clouds typically consist of thousands to millions of points arranged in a 3D coordinate system with the hope that they represent true dimensions of real world objects and landscapes. They are a digital twin of the physical world that allows us the measure and manipulate with software. Point clouds are typically stored in a [.las](https://en.wikipedia.org/wiki/LAS_file_format) format and can be viewed in many programs such as [CloudCompare](https://www.danielgm.net/cc/), QGIS, and ArcGIS.  

<br/>

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/point_cloud_examples.png" width=800>

<br/>
<br/>

<img src="https://copc.io/COPC_IO-Logo-2color.png" width=300>

<br/>
<br/>

The [Cloud Optimized Point Cloud](https://copc.io/) developed by [HOBU](https://hobu.co/) is similar in concept to the [COG](Cloud-Optimized-Geotiffs). It is an `.laz`(lasZip) format with additional point data organized in a clustered [octree](https://en.wikipedia.org/wiki/Octree). This is similar to how a COG uses overviews and tiles. The octree organization allows for http streaming of point cloud data from cloud storage (AWS S3, Google Cloud Storage, Azure Blob Storage, etc.) to a web browser or other applications. Just like a [COG](Cloud-Optimized-Geotiffs), it enables you to stream portions of point cloud and eliminates the need to download large datasets to a local machine for visualization and analysis. 

COPC is based on the open source compression file format, `*.LAZ`, which was developed by Martin Isenburg and is licensed by his company [RapidLASso](https://rapidlasso.de/) 

For technical information on the formats, see the [COPC Specification](https://copc.io/copc-specification-1.0.pdf) and the [LAS Standard](https://www.asprs.org/a/society/committees/standards/LAS_1_4_r13.pdf).

## Example COPCs Online

Here is a drone-based point cloud in the COPC format. It is 686 mb and stored in Cyverse Data Store [here](https://data.cyverse.org/dav-anon/iplant/home/jgillan/USGA/imagery_products/hole17_point_cloud.copc.laz). You can view it [here](https://viewer.copc.io?state=ee15e0b9ae036865eaada9f398c2d27de94c2cde71bd92cf117156296bf46ab0) using the [COPC Viewer](https://viewer.copc.io/).

<a href="https://viewer.copc.io?state=ee15e0b9ae036865eaada9f398c2d27de94c2cde71bd92cf117156296bf46ab0" target="blank" rel="copc">
  <img src="https://github.com/jeffgillan/cloud-native-geospatial/blob/main/docs/images/copc1.png" width="400" style="display: block; margin: auto;">
</a>

<br/>
<br/>

[Here](https://viewer.copc.io/?copc=https://data.cyverse.org/dav-anon/iplant/home/tswetnam/agic-2022/USGS_LPC_AZ_VerdeKaibab_B2_TL_2018_LAS_2019.copc.laz) is another COPC example. It is 3DEP lidar data over Prescott, AZ. It is also stored in the Cyverse Data Store [here](https://data.cyverse.org/dav-anon/iplant/home/tswetnam/agic-2022/USGS_LPC_AZ_VerdeKaibab_B2_TL_2018_LAS_2019.copc.laz).


## Stream COPCs into QGIS

For tips on installing QGIS click [here](https://www.gillanscience.com/cloud-native-geospatial/copc/#stream-copcs-into-qgis)

<br/>

Now that you have access to QGIS, let's stream a COPC into the application.

1. Open QGIS

2. In the "Layers" menu, go to "Add Layer" and then "Add Point Cloud Layer" 

3. Choose the Source Type and select "Protocol: HTTP(s), cloud, etc" for a file on your computer
    
4. Enter a valid `https://` in the `URl` field for a COPC you found online
    * Here are a few examples to try. The first is the golf course point cloud located in the Cyverse Data Store: https://data.cyverse.org/dav-anon/iplant/home/jgillan/USGA/imagery_products/hole17_point_cloud.copc.laz

    * The next example is 3DEP LiDAR data over Prescott, AZ which is also stored in the Cyverse Data Store: https://data.cyverse.org/dav-anon/iplant/home/tswetnam/agic-2022/USGS_LPC_AZ_VerdeKaibab_B2_TL_2018_LAS_2019.copc.laz

5. Click "Add" and the point cloud will stream into QGIS. By default, the point cloud will be displayed in 2D. You can change to a 3D view by going to 'View' menu and selecting '3D map views' and then 'New 3D Map View'


## Create your own COPC

![blah](https://pdal.io/_images/pdal_logo.png)

The best toolset to create your own COPC point clouds is [Point Data Abstraction Library (PDAL)](https://pdal.io), which is a command line tool for translating and manipulating point cloud data.

* Installing PDAL
    * Install to local machine to system PATH: <br/>
    https://pdal.io/en/2.6.0/download.html#download

    * Install using conda: <br/>
    `conda create --yes --name pdal --channel conda-forge pdal`

1. Download a small `laz` file from Cyverse Data Store [here](https://data.cyverse.org/dav-anon/iplant/home/jgillan/cog_test/tree.laz
)

2. Go into the directory where you downloaded the file

    On the command line, you would type: <br/>
    `cd ~/Downloads`

3. Execute the PDAL command to convert the `laz` file to `copc.laz`: <br/>
    `pdal translate tree.laz tree.copc.laz`

    You should now have the `copc.laz` file in your directory. The new file should be larger (1.6 m) than the original `laz` file (1.0 m). This is because the `copc.laz` file has additional data that is used to organize the point cloud into an octree.

4. You can upload your file `tree.copc.laz' to Cyverse Data Store for streaming into applications. Please see [this material](cog.md#use-cyverse-to-store-and-share-your-cog) for a tutorial of uploading to Cyverse Data Store. 

<br/>
<br/>

## Entwine Point Tiles

<img src="https://entwine.io/_images/entwine_logo_2-color.png" width=300>

[Entwine](https://entwine.io)(EPT) is another cloud-optimized format with similar function to COPC. This format is a few years older than COPC. While COPC is a single compressed file, the EPT consists of many small files (binary and .json) that are organized in a directory structure. 

HoBu was contracted by the USGS to process all of the 3DEP lidar data, these are now hosted on commercial cloud in both reqestor pays buckets and FOR FREE as Entwine Point Tiles: [https://usgs.entwine.io/](https://usgs.entwine.io/)

* More information about these datasets can be found at https://registry.opendata.aws/usgs-lidar/ and at its GitHub page at https://github.com/hobu/usgs-lidar/

* [Jupyter Notebooks](https://github.com/OpenTopography/OT_3DEP_Workflows) to work directly with LiDAR EPT data from USGS 3DEP program. Created by [Open Topography](https://opentopography.org/).  

* Generate and visualize DEMs (DTMs and DSM) from USGS 3D Elevation Program (3DEP) lidar data for user-defined area of interest [![Open Colab Notebook](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ua-datalab/Geospatial_Workshops/blob/main/notebooks/01_3DEP_Generate_DEM_User_AOI.ipynb)