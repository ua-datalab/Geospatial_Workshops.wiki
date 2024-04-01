
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/planetary_logo.png" width=800>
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

### Planetary Computer Hub

https://pccompute.westeurope.cloudapp.azure.com/compute/hub/login?next=%2Fcompute%2Fhub%2F

Use Planetary Computer through your [Local Visual Studio Code](https://planetarycomputer.microsoft.com/docs/overview/ui-vscode/)

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/planetary_hub.png" width=700>

<br/>
<br/>