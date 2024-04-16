
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/planetary_logo.png" width=800>
<br/>

### Watch a Recording of the Workshop

<a href="https://www.youtube.com/watch?v=B7vEPEh_xrk&list=PLohiBOvMMwCsICfZRYmnAIW3xNb1Gvpis&index=9">
    <img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/planetary_computer_video.png" alt="Example Image" width="400" height="250"/>
</a>

<br/>
<br/>

## Summary 

[Microsoft Planetary Computer](https://planetarycomputer.microsoft.com/) is a platform designed to advance environmental sustainability and Earth science through the power of cloud computing. It provides a comprehensive Data Catalog that includes petabytes of Earth systems data, hosted on Azure and made freely available to users. The platform is equipped with APIs to facilitate easy searching and accessing of the data needed across this vast catalog.

It is similar in concept to [Google Earth Engine](https://github.com/ua-datalab/Geospatial_Workshops/wiki/Google-Earth-Engine). The main differences are that Planetary Computer relies on existing tools (e.g., python, JupyterLab, R, Rstudio, STAC) whereas Earth Engine has built there own processing libraries and integrated development environment (Code Editor).  

<br/>
<br/>

## Data Catalog

The main [Data Catalog](https://planetarycomputer.microsoft.com/catalog) includes petabytes of environmental monitoring data, in consistent, analysis-ready formats. All of the datasets below can be accessed via Azure Blob Storage, and can be used by developers whether you're working within or outside of our Planetary Computer Hub. You can use the [Explorer](https://planetarycomputer.microsoft.com/explore?c=49.5661%2C20.8990&z=1.43&v=2) to visualize and search for data in the catalog. 

All Planetary Computer datasets are indexed using SpatioTemporal Asset Catalogs (STAC). This makes it easy to find and use data programmatrically with python or R scripting.

The Planetary Computer STAC API address is https://planetarycomputer.microsoft.com/api/stac/v1/. 

You can browse the [Planetary Computer STAC API](https://radiantearth.github.io/stac-browser/#/external/planetarycomputer.microsoft.com/api/stac/v1/?.language=en) using the Radiant Earth Browser

<br/>
<br/>

## Accessing Cloud Computing Resources

There are a few different ways to access the computing resources of Planetary Computer

### Planetary Computer Hub

Logging into the [Hub](https://planetarycomputer.microsoft.com/compute), users are invited to start a virtual machine and have a few choices on the computing environment. You can launch a JupyterLab with geospatial python libraries pre-installed or you can launch a JuypterLab specifically with a GPU for machine learning. You also have the option to run R code within a Jupyter Environment.  

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/planetary_hub.png" width=550>

<br/>
<br/>

You can also access Planetary Computer through your [Local Visual Studio Code](https://planetarycomputer.microsoft.com/docs/overview/ui-vscode/), through [Github Codespaces](https://planetarycomputer.microsoft.com/docs/overview/ui-codespaces/), or through [QGIS](https://planetarycomputer.microsoft.com/docs/overview/qgis-plugin/).

<br/>
<br/>

## Code Examples

Once a cloud instance of JupyterLab has been launched, please read the 'README' document. It conatains many examples and tutorials you can check out to get started with python analysis. Any tools available in the Python or R ecosystem can be used in the JupyterLab.   
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/planetary_readme.png" width=600>

<br/>
<br/>

## Scaling Your Analysis

Within a JupyterLab hosted in Planetary Computer, users have the ability to request larger processing resources if you are working with large datasets. Instead of using just one computing node, you can request multiple nodes using a tool called [Dask](https://planetarycomputer.microsoft.com/docs/quickstarts/scale-with-dask/). It is very easy to use and there are tutorials to show you exactly how to scale you analysis. 


