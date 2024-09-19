Workshops sessions are recorded and posted to the [UA Datalab Youtube Channel](https://www.youtube.com/playlist?list=PLohiBOvMMwCsICfZRYmnAIW3xNb1Gvpis) about 1 week after the live session.

<br>

[Detecto](https://detecto.readthedocs.io/en/latest/) is a light weight python library built on top of deep learning framework Pytorch. 

By default, Detecto uses the convolutional neural network architecture [Faster R-CNN](https://arxiv.org/pdf/1506.01497) ResNet-50 FPN. The architecture was pre-trained on the [COCO](https://cocodataset.org/#home) (common objects in context) dataset which contains over 330,000 images, each annotated with 80 object classes (e.g., person, bicycle, car, motorcycle, airplane, bus, train, truck, boat, kite, knife, spoon, tv, book). The images and labels are generally not from aerial view points. Therefore, Detecto is not ready to identify objects in aerial images out-of-the-box. It has to be trained to do so. 

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/coco_labels.png" width=450>
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/coco_labels2.png" width=450>



<figure markdown="span">
  ![coco](https://www.github.com/ua-datalab/Geospatial_Workshops/blob/main/images/coco_labels2.png){width="450"}
  <figcaption markdown="span"> Training image examples from the COCO dataset. </figcaption>
</figure>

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
CNN models can take a few different approaches to image classification. Deepforest specifically carries out object detection. 
<br/>

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/class_approaches.png" width=600>
Object labels need to be in an xml file using the PASCAL VOC format. Try [Label Studio](https://labelstudio.io) tool to create labels. 


NWPU VHR-10 dataset (
[Cheng et al., 2014a](https://www.sciencedirect.com/science/article/pii/S0924271616300144#b0215)
).
[1](https://www.sciencedirect.com/science/article/pii/S0924271616300144#fn1)
 This is a challenging 10-class geospatial object detection dataset, which can be used for both single class and multi-class objects detection. These ten classes of objects are airplane, ship, storage tank, baseball diamond, tennis court, basketball court, ground track field, harbor, bridge, and vehicle. This dataset contains totally 800 VHR optical RSIs, from which 757 airplanes, 302 ships, 655 storage tanks, 390 baseball diamonds, 524 tennis courts, 159 basketball courts, 163 ground track fields, 224 harbors, 124 bridges, and 477 vehicles were manually annotated with axis-aligned bounding boxes used for ground truth. 715 color images were acquired from Google Earth with the spatial resolution ranging from 0.5-m to 2-m, and 85 pansharpened color infrared (CIR) images were acquired from Vaihingen data with a spatial resolution of 0.08-m.

https://huggingface.co/datasets/satellite-image-deep-learning/SODA-A


### Run the Jupyter Notebook in Google Colab
One option to run the notebook is in Google Colab. This is probably the easiest option to get started. Google provides you with a virtual machine with optional (but limited) GPU resources. [![Open Colab Notebook](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ua-datalab/Geospatial_Workshops/blob/main/notebooks/detecto_geospatial.ipynb)
