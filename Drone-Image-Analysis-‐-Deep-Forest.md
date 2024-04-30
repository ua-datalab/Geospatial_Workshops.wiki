## DeepForest Summary

[DeepForest](https://deepforest.readthedocs.io/en/latest/index.html) is a python library built for identifying tree crowns from high-resolution imagery. It works well with drone imagery and high resolution airplane imagery. 

DeepForest uses a deep learning [convolutional neural network](https://github.com/ua-datalab/MLWorkshops/wiki/Convolutional-Neural-Networks) algorithm to identify and put bounding boxes around predicted tree crowns. The algorithm is built using [torchvision](https://pytorch.org/vision/stable/index.html). 

DeepForest provides a pre-trained model capable of identifying many types of trees. However, it may not work perfectly in your area of interest. It may produce false positives (ie, objects that are not actually trees) and false negatives (ie, fail to identify all trees in an image). To improve the pre-trained model, users can incorporate their own training data to fine-tune the model to fit specific areas of interest. 


<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/golf_course.png" width=400>
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/golf_course_trees.png" width=400>

## Label Imagery for Training
Labeling training data can be done on georeferenced or non-georeferenced imagery. For georeferenced imagery, we will use QGIS for the labeling.

1. With QGIS launched, add the georeferenced image into display: _Layer_ >>> _Add Layer_ >>> _Add Raster Layer_

2. Right Click somewhere on the toolbars and turn on _Shape Digitizing Toolbar_

3. Create a _New Shapefile Layer_

3. Toggle the _Editing_ button 

4. Click _Add Polygon Feature_

5. On the _Shape Digitizing Toolbar_, select the tool called _Rectangle From Extent_

6. Digitize rectangles around trees 

7. Save Layer Edits

8. Toggle the Editing button to stop editing of the shapefile. 

## Jupyter Notebook Example

Python code to predict and train imagery using DeepForest is available using [Cyverse](https://cyverse.org). To access this jupyter notebook, users must have an account with Cyverse. Sign up for an account [here](https://user.cyverse.org/signup).

### Instructions to Launch Jupyter Notebook using Cyverse

1. Click this button 
<a href="https://de.cyverse.org/apps/de/c2227314-1995-11ed-986c-008cfa5ae621/launch?saved-launch-id=f7eadb21-1b78-4da9-b587-baf0b5fc527e" target="_blank" rel="noopener noreferrer"><img src="https://de.cyverse.org/Powered-By-CyVerse-blue.svg"></a>



Load Jupyter Notebook from URL
https://raw.githubusercontent.com/ua-datalab/Geospatial_Workshops/main/notebooks/deepforest.ipynb


## Resources

[Full DeepForest documentation](https://deepforest.readthedocs.io/en/latest/) 

[Weecology DeepForest github repository](https://github.com/weecology/DeepForest)

[Deep Learning Youtube Playlist](https://www.youtube.com/watch?v=aircAruvnKk&list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) from 3Blue1Brown

['But what is a convolution?'](https://www.youtube.com/watch?v=KuXjwB4LzSA&t=23s) from 3Blue1Brown
