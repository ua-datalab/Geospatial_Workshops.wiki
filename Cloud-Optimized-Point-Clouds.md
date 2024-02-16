
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/lidar_tree%20(1).png" width=300>

<a href="https://copc.io" style="float:center" target="blank" rel="copc">![copc](https://copc.io/COPC_IO-Logo-2color.png){ width="200" } </a> 

<br/>

The [Cloud Optimized Point Cloud](https://copc.io/) developed by [HOBU](https://hobu.co/) is similar in concept to the [COG](Cloud-Optimized-Geotiffs). It is an `.laz`(lasZip) format with additional point data organized in a clustered [octree](https://en.wikipedia.org/wiki/Octree). This is similar to how a COG uses overviews and tiles. The octree organization allows for http streaming of point cloud data from cloud storage (AWS S3, Google Cloud Storage, Azure Blob Storage, etc.) to a web browser or other applications. Just like a [COG](Cloud-Optimized-Geotiffs), it enables you to stream portions of point cloud and eliminates the need to download large datasets to a local machine for visualization and analysis. 