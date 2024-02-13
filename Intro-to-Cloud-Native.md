<image src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/towers_cloud.png" width=500>


### Watch a Recording of the Workshop

<a href="https://www.youtube.com/watch?v=LSCUuOh3-wU">
    <img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/cloud_native_video.png" alt="Example Image" width="400" height="250"/>
</a>

## Let's Use the Cloud!

<img align="right" width="300" height="300" src="https://github.com/jeffgillan/cloud-native-geospatial/blob/main/docs/images/cloud_graphic.png">


GIS and Remote Sensing have become essential tools in many industries and fields of study. The amount of data being collected, analyzed, and available on the web is growing exponentially. So much so that the traditional model of downloading data to your individual desktop computers (for analysis and storage) is becoming a major limitation. 

Cloud Native Geospatial aims to shift the 'Download' model by moving many aspects of data storage, sharing, and compute onto the web using cloud infrastructure. These advances hold the potential to foster collaborations, promote data-driven discovery, drive scientific innovation, increase transparency and improve reproducibility.

<img align="center" width="300" src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/cloud_native_model.png">

<br/>
<br/>
<br/>
<br/>

## Data Storage
In a Cloud Native model, geospatial data should be stored in cloud object storage and be available to anyone through a public url. Commercial object storage providers include [Amazon S3](https://aws.amazon.com/s3/), [Google Cloud Storage](https://cloud.google.com/storage), and [Microsoft Azure Blob Storage](https://azure.microsoft.com/en-us/services/storage/blobs/). For the academic and research communities, storage options include [Cyverse Data Store](https://cyverse.org/data-store) and [Open Storage Network](https://www.openstoragenetwork.org/). These are often significantly cheaper than commercial providers. 

Utilizing existing cloud storage infrastructure eliminates the need for data providers to maintain their own servers (and APIs) and allows them to focus more on their mission. It empowers individuals to easily share their data on the web while eliminating costly local storage. Cloud storage is also a great solution for never losing your data due to hardware failure. [Abernathey et al. (2021)](https://doi.org/10.1109/MCSE.2021.3059437) provides a excellent overview of the benefits of cloud storage.

<img align="center" width="300" height="300" src="https://github.com/jeffgillan/cloud-native-geospatial/blob/main/docs/images/cloud_storage.png">

<br/>
<br/>
<br/>
<br/>

## Data Sharing 
Sharing of geospatial data from cloud storage can be greatly improved with the use of **Cloud Native Formats**. These formats are designed to be used in the cloud and are built for http streaming. This means that users can view and analyze data without downloading the entire dataset. Analagously, this is like going from the original [Napster](https://en.wikipedia.org/wiki/Napster) model of downloading music to the Spotify model of streaming music.

There is a cloud native format to fit almost any geospatial data type. For example, [FlatGeoBuf](https://www.gillanscience.com/cloud-native-geospatial/flatgeobuf/) is a cloud native format for vector data, [Cloud Optimized GeoTIFF (COG)](https://github.com/ua-datalab/Geospatial_Workshops/wiki/Cloud-Optimized-Geotiffs) is a cloud native format for raster data, and [Cloud Optimized Point Cloud (COPC)](https://github.com/ua-datalab/Geospatial_Workshops/wiki/Cloud-Optimized-Point-Clouds) is a cloud native format for point cloud data. [Zarr](https://github.com/ua-datalab/Geospatial_Workshops/wiki/Intro-to-Xarray-&-Zarr) is cloud native formats that can be used for multi-dimensional raster data.

<img align="" width="100" height="30" src="https://brands.home-assistant.io/_/geo_json_events/logo.png">

<img align="" width="100" height="60" src="https://www.cogeo.org/images/logo/Cog-02.png">

<img align="" width="200" height="100" src="https://zarr.readthedocs.io/en/stable/_static/logo1.png">

<img align="" width="200" height="60" src="https://copc.io/COPC_IO-Logo-2color.png">

<br/>

<br/>

<br/>
<br/>

### Cloud Optimized Geotiffs (COGs)

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/tiles_overviews.png" width=400>

<br/>

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/cog_equation.png" width=400>

#### How are COGs different from XYZ and WMTS tiles?

Web mapping tile services (WMTS) and XYZ tiles (slippy maps) are primarily designed for efficient map display in web environments. Their main goal is to provide quick and seamless map visualizations over the internet by serving small, pre-defined tiles at multiple zoom levels. These tiles are ideal for web maps where users might pan and zoom around the globe, as the small tiles can be fetched and displayed rapidly.

If you want to do actual analysis, you need the full resolution of the data. COGs provide you the full resolution at customizable extents. **In summary, COGs are designed for efficient access to high-resolution raster data, while XYZ and WMTS tiles are designed for efficient map display.**


<br/>
<br/>

### SpatioTemporal Asset Catalogs (STAC)

<img align="" width="200" height="100" src="https://d33wubrfki0l68.cloudfront.net/22691a3c3002324451ed99f4009de8aab761e1b7/d24da/public/images-original/stac-01.png">

Another effort to improve data sharing is the [SpatioTemporal Asset Catalog (STAC)](https://github.com/ua-datalab/Geospatial_Workshops/wiki/SpatioTemporal-Asset-Catalogs-(STAC)). It is a [json](https://en.wikipedia.org/wiki/JSON) based metadata and API standard for geospatial data. It's goal is to make geospatial data more easily worked with, indexed, and discovered. Many groups in the geospatial world (e.g, Microsoft, Planet, NASA) have adopted STAC as a metadata standard for sharing their data. When geospatial data is described using STAC standards, the data can be anywhere in cloud storage. Discovery of STAC catalogs happens at central hubs such as [STACIndex.org](https://stacindex.org) and the [Radiant Earth Browser](https://radiantearth.github.io/stac-browser/#/). Using this model, we can build a single giant catalog for geospatial data!

<image src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/stac_model.png" width=500>

<br/>
<br/>
<br/>
<br/>

## Cloud Compute 
Cloud Computing is all about moving geospatial analysis and computation from your local machine to a remote machine in the cloud. This approach has several advantages over traditional desktop computing.

<br/>

### Advantages of Cloud Computing

* With cloud computing, you can avoid the upfront cost and complexity of owning and maintaining your own IT infrastructure

* Cloud computing allows groups or individuals to scale up (or down) their operations quickly as their computing needs change

* Cloud computing allows users to access their data and applications from anywhere, on any device, at any time

* Geospatial in the cloud empowers colleagues to work directly together on the same data, models, and applications. The same way that [Google Docs](https://www.google.com/docs/about/) allows multiple people to work on the same document at the same time

<br/>

<br/>

The most prominent examples of geospatial cloud computing are [Google Earth Engine](https://earthengine.google.com/) and [Microsoft Planetary Computer](https://planetarycomputer.microsoft.com/). Both of these platforms provide access to large amounts of geospatial data and have built-in tools for analysis and visualization. You have the ability to bring your own data to these platforms by storing in cloud storage and using cloud native formats. 

<img align="" width="300" height="200" src="https://github.com/jeffgillan/cloud-native-geospatial/blob/main/docs/images/GEE.png">
<img align="" width="300" height="100" src="https://github.com/jeffgillan/cloud-native-geospatial/blob/main/docs/images/MPC2.jpeg">

### Cloud-Based Integrated Development Environments

* [Google CoLab](https://colab.google/) - Google's CoLaboratory starts a Jupyter Notebook, limited in size but can be increased with subscription

* [Github CodeSpaces](https://github.com/features/codespaces) - Starts a VS Code instance from a Github repository which can be variably sized (requires subscription)

* [Posit Workbench](https://posit.co/products/enterprise/workbench/) - Cloud Instances of RStudio, Jupyter, and VS Code

* [MyBinder.org](https://mybinder.org/) - Starts a defined environment (Rstudio, Jupyter, VS Code) from a Github repository, limited in size

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/IDEs.png" width=400>

<br/>
<br/>
<br/>
<br/>

## Cyverse

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/cyverse_float.gif" width=400>

<br/>
<br/>

Housed at the University of Arizona, Cyverse is a one-of-a-kind cloud computing system for the academic and research communities. It's mission is to design, deploy and expand a national cyberinfrastructure for scientific research and to train scientists how to use it. Cyverse (originally called Iplant) has been in existence for 16 years; has spent $120M in research funds; has 135,000 registered users; and has facilitated 1,700 peer-reviewed publications across many scientific fields such as plant genetics, genomics, astronomy, geosciences, health, and agriculture. **Cyverse is completely Free for UA students, staff, and faculty.**

* [Cyverse homepage](https://cyverse.org)

* [Cyverse Self-Guided Course](https://cyverse-learning-materials.github.io/cyverse_mooc/)

<br/>
<br/>

<image src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/cyverse_overview.png" width=800>

<br/>
<br/>

### Data Store

<image src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/data_store.png" width=300>

* Object cloud storage similar to Azure Blob, or Amazon S3
* I/O Accessible through website and command line
* Makes your data shareable through a URL. Stream cloud native data
* Can be public/private, shared with anyone, set permission levels
* Data can be permanently stored in the Data Commons and receive a digital object identifyer (DOI)

<br/>

### Discovery Environment

* Launch and run cloud instances of software applications like Jupyter Notebooks, QGIS, Rstudio, VSCode

* Large CPU, GPU, and memory resources

* Ability to run your own containerized software application

### Jetstream2

Cyverse is a partner in [Jetstream2](https://jetstream-cloud.org/index.html), which is a national cyberinfrastructure funded by the National Science Foundation. Housed primarily at Indiana University, Jetstream2 is cloud computing a grand scale! Any funded research in the USA could get computing allocation on Jetstream2. 

<image src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/jetstream2_logo.png" width=400>

<br/>

<image src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/internet2.png" width=550>

<br/>

### Cacao

Cyverse has developed the platform Cloud Automation & Continuous Analysis Orchestration [(CACAO)](https://cyverse.org/cacao) to make it easier to deploy and provision virtual machines in a cloud environment. Known as Infrastructure-as-code, with a few clicks, a user can generate any size of virtual computing to do their scientific analysis. Cacao is cloud agnostic which means it can run in Jetstream2 but also AWS, AZURE, and Google Cloud. 

<image src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/cacao.png" width=400>


<br/>
<br/>

## Resources  

Abernathey, R. P.  et al. (2021) "Cloud-Native Repositories for Big Scientific Data," in Computing in Science & Engineering, vol. 23, no. 2, pp. 26-35, 1 March-April 2021, https://doi.org/10.1109/MCSE.2021.3059437

[Chris Holmes's blog on Cloud Native](https://www.ogc.org/blog-article/towards-a-cloud-native-ogc/)

[Cloud-Native Geospatial Outreach Event - April 2022 - from Open Geospatial Consortium (OGS)](https://www.youtube.com/watch?v=hprPIr9Vt4M&list=PLQsQNjNIDU87yUFyKy1seaiRps389RPwk)

Gentemann, C. L., et al. (2021). “Science Storms the Cloud”. AGU Advances, 2, e2020AV000354. https://doi.org/10.1029/2020AV000354

[Mapscaping Podcast on Cloud Native Geospatial](https://mapscaping.com/podcast/cloud-native-geospatial/)