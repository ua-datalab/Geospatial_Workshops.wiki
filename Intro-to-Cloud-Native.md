<img src="https://github.com/jeffgillan/cloud-native-geospatial/blob/main/docs/images/cloudy.gif" width=400>


The future of geographic information systems (GIS) and geoinformatics is in the cloud. Geospatial data are some of the largest and most important data produced today. Working with the massive volume of GIS data that are now hosted on commercial cloud requires GIS specialists and researchers to take a cloud-native approach to working with their data.  

Geospatial data formats are evolving toward being completely cloud-native, meaning that they can be instantly searched, queried, and analyzed on the cloud using cyberGIS without the expectation that they be downloaded to a local workstation or laptop for analysis. There is already a growing ecosystem of software applications for working with these data which are open-source and open-access.  

## Let's Use the Cloud!

<img align="right" width="300" height="300" src="https://github.com/jeffgillan/cloud-native-geospatial/blob/main/docs/images/cloud_graphic.png)">


GIS and Remote Sensing have become essential tools in many industries and fields of study. The amount of data being collected, analyzed, and available on the web is growing exponentially. So much so that the traditional model of downloading data to your individual desktop computers (for analysis and storage) is becoming a major limitation. 

Cloud Native Geospatial aims to shift the 'Download' model by moving many aspects of data storage, sharing, and compute onto the web using cloud infrastructure. These advances hold the potential to foster collaborations, promote data-driven discovery, drive scientific innovation, increase transparency and improve reproducibility.


<img align="right" width="300" height="300" src="https://github.com/jeffgillan/cloud-native-geospatial/blob/main/docs/images/cloud_storage.png">

### Data Storage
In a Cloud Native model, geospatial data should be stored in cloud object storage and be available to anyone through a public url. Commercial object storage providers include [Amazon S3](https://aws.amazon.com/s3/){target=_blank}, [Google Cloud Storage](https://cloud.google.com/storage){target=_blank}, and [Microsoft Azure Blob Storage](https://azure.microsoft.com/en-us/services/storage/blobs/){target=_blank}. For the academic and research communities, storage options include [Cyverse Data Store](https://cyverse.org/data-store){target=_blank} and [Open Storage Network](https://www.openstoragenetwork.org/){target=_blank}.

Utilizing existing cloud storage infrastructure eliminates the need for data providers to maintain their own servers (and APIs) and allows them to focus more on their mission. It empowers individuals to easily share their data on the web while eliminating costly local storage. Cloud storage is also a great solution for never losing your data due to hardware failure. [Abernathey et al. (2021)](https://doi.org/10.1109/MCSE.2021.3059437){target=_blank} provides a excellent overview of the benefits of cloud storage.