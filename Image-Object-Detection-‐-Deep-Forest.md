Workshops sessions are recorded and posted to the [UA Datalab Youtube Channel](https://www.youtube.com/playlist?list=PLohiBOvMMwCt1UL1xFPOsvTzsdoRnTzIB) about 1 week after the live session.
<br/>
<br/>

## DeepForest Summary

[DeepForest](https://deepforest.readthedocs.io/en/latest/index.html) is a python library built for identifying tree crowns (and birds) from high-resolution imagery. It works well with drone imagery and high resolution airplane imagery. 

DeepForest provides a pre-trained model capable of identifying many types of trees. However, it may not work perfectly in your area of interest. It may produce false positives (ie, objects that are not actually trees) and false negatives (ie, fail to identify all trees in an image). To improve the pre-trained model, users can incorporate their own training data to fine-tune the model to identify your specific trees of interest. 


<br/>

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/golf_course.png" width=400>
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/golf_course_trees.png" width=400>

_The images above show a drone image of a golf course and the DeepForest pre-trained model applied to detect trees._ 

<br/>
<br/>

## How DeepForest Works

DeepForest uses a deep learning [convolutional neural network](https://github.com/ua-datalab/MLWorkshops/wiki/Convolutional-Neural-Networks) algorithm to identify and put bounding boxes around predicted tree crowns. The algorithm is built using [torchvision](https://pytorch.org/vision/stable/index.html), which is part of the python library PyTorch. 

DeepForest uses RetinaNet, which is one stage object detection model. RetinaNet consists of two major components, 1. a pre-trained convolutional neural network called ResNet50 and 2. a feature pyramid network (FPN). For a deeper look at the model architecture, please see [this article](https://towardsdatascience.com/review-retinanet-focal-loss-object-detection-38fba6afabe4). 

<br/>
<br/>

## The Power of CNNs

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/pondo_pine.png" width=250>
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/mesquite.png" width=250>
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/willow.png" width=250>

A convolutional neural network can be trained to identify objects in an image analogously to how humans can identify objects. For example, look at the aerial images of tree species above. The human brain can easily tell that these are probably 3 distinct tree species (from left to right: ponderosa pine, mesquite, willow). We can look at features such as crown shape and leaf architecture to help us identify a tree. For a computer, however, this is very challenging. 

Traditional image analysis approaches such as looking at color values of individual pixels or grouping adjacent pixels based on similar values (i.e., objects), will both likely to fail at the task of identifying trees in high-resolution images. 

Please watch these VERY useful videos to understand how Convolutional Neural Networks operate:

* [What are Convolutional Neural Networks (CNNs)?](https://www.youtube.com/watch?v=QzY57FaENXg) from IBM Technology

* [But what is a neural network?](https://www.youtube.com/watch?v=aircAruvnKk&list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) from 3Blue1Brown

* [How Convolutional Neural Networks Work](https://www.youtube.com/watch?v=FmpDIaiMIeA) from Brandon Rohrer

* [Convolutional Neural Networks Explained (CNN Visualized)](https://www.youtube.com/watch?v=pj9-rr1wDhM) from Futurology 

<br/>
CNN models can take a few different approaches to image classification. Deepforest specifically carries out object identification. 
<br/>

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/class_approaches.png" width=600>



<br/>
<br/>


<br/>
<br/>

## Jupyter Notebook Example

I have pre-written python code in a Jupyter Notebook that will you show:

1. How to apply the pre-trained DeepForest model on imagery to identify trees

2. How to bring in training data from which to fine-tune the model to better fit the trees you are trying to identify

3. How to start a training run using GPU computing resources

4. How to output and assess the quality of the prediction model 

5. How to upload your fine-tuned model to [Hugging Face](https://huggingface.co/)


<br/>

### Run the Jupyter Notebook in Google Colab
One option to run the notebook is in Google Colab. This is probably the easiest option to get started. Google provides you with a virtual machine with optional (but limited) GPU resources. [![Open Colab Notebook](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ua-datalab/Geospatial_Workshops/blob/main/notebooks/deepforest_colab.ipynb)

<br/>

### Run the Jupyter Notebook in Cyverse

[Cyverse](https://cyverse.org) is an excellent place for scientific analysis and data storage and is meant to be a resource for University of Arizona personnel. To run DeepForest on a Cyverse hosted jupyter notebook, users must have an [account](https://user.cyverse.org/signup) with Cyverse.

<br/>


1. Click this button 
<a href="https://de.cyverse.org/apps/de/c2227314-1995-11ed-986c-008cfa5ae621/launch?saved-launch-id=f7eadb21-1b78-4da9-b587-baf0b5fc527e" target="_blank" rel="noopener noreferrer"><img src="https://de.cyverse.org/Powered-By-CyVerse-blue.svg"></a>
<br/>

2. Click through the notebook launch sequence and choose the computing resources you would like to use.

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/jupyter_launch.gif" width=700>

<br/>

3. Once Jupyter has been launched, go to _File_ >>> _Open from URL_. Paste the following URL: _https://raw.githubusercontent.com/ua-datalab/Geospatial_Workshops/main/notebooks/deepforest_cyverse.ipynb_


<br/>

<br/>
<br/>

## Label Imagery for Training
Labeling training data can be done on georeferenced or non-georeferenced imagery. For georeferenced imagery, we will use QGIS for the labeling.

<br/>
<br/>

1. With QGIS launched, add the georeferenced image into display: _Layer_ >>> _Add Layer_ >>> _Add Raster Layer_
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/raster_layer.png" width=600>

<br/>
<br/>

2. Right Click somewhere on the toolbars and turn on _Shape Digitizing Toolbar_
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/shape_toolbar.png" width=400>

<br/>
<br/>

3. Create a _New Shapefile Layer_
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/new_shp.png" width=50>

<br/>
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/new_shp_save.png" width=600>

<br/>
<br/>

4. Toggle the _Editing_ button 
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/edit.png" width=50>

<br/>
<br/>

5. Click _Add Polygon Feature_
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/polygon.png" width=50>

<br/>
<br/>

6. On the _Shape Digitizing Toolbar_, select the tool called _Rectangle From Extent_
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/rectangle.png" width=250>

<br/>
<br/>

7. Digitize rectangles around trees 
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/tree_boxed.png" width=400>

<br/>
<br/>

8. Save Layer Edits
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/save.png" width=50>

<br/>
<br/>

9. Toggle the Editing button to stop editing of the shapefile. 
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/edit.png" width=50>



## Resources

[Full DeepForest documentation](https://deepforest.readthedocs.io/en/latest/) 

[Weecology DeepForest github repository](https://github.com/weecology/DeepForest)

