Workshops sessions are recorded and posted to the [UA Datalab Youtube Channel](https://www.youtube.com/playlist?list=PLohiBOvMMwCt1UL1xFPOsvTzsdoRnTzIB) about 1 week after the live session.

<br>

## Detecto Summary

[Detecto](https://detecto.readthedocs.io/en/latest/) is a light weight python library built on top of deep learning framework [Pytorch](https://pytorch.org/). 

By default, Detecto uses the convolutional neural network architecture [Faster R-CNN](https://arxiv.org/pdf/1506.01497) ResNet-50 FPN. The architecture was pre-trained on the [COCO](https://cocodataset.org/#home) (common objects in context) dataset which contains over 330,000 images, each annotated with 80 object classes (e.g., person, bicycle, car, motorcycle, airplane, bus, train, truck, boat, kite, knife, spoon, tv, book). The images and labels are generally not from aerial view points. Therefore, Detecto is not ready to identify objects in aerial images out-of-the-box. It has to be trained to do so. 

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/coco_labels.png" width=500>
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/coco_labels2.png" width=500>


<br/>
<br/>

## Convolutional Neural Networks


Traditional image analysis approaches such as looking at color values of individual pixels or grouping adjacent pixels based on similar values (i.e., objects), will both likely to fail at the task of identifying objects in high-resolution images. 

A convolutional neural network (CNNs) can be trained to identify objects in an image more analogously to how humans can identify objects. We generally look at multiple features of an object to decide what the object is. For example, if presented with an image of a tree, we may look at features such as crown shape, leaf architecture, and color to help us identify the object as a tree. 

Please watch these VERY useful videos to understand how Convolutional Neural Networks operate:

* [What are Convolutional Neural Networks (CNNs)?](https://www.youtube.com/watch?v=QzY57FaENXg) from IBM Technology

* [But what is a neural network?](https://www.youtube.com/watch?v=aircAruvnKk&list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) from 3Blue1Brown

* [How Convolutional Neural Networks Work](https://www.youtube.com/watch?v=FmpDIaiMIeA) from Brandon Rohrer

* [Convolutional Neural Networks Explained (CNN Visualized)](https://www.youtube.com/watch?v=pj9-rr1wDhM) from Futurology 

<br/>
<br/>

CNN models can take a few different approaches to image classification. Detecto specifically carries out object detection. 
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/class_approaches.png" width=600>

<br/>

<br/>
<br>

### Geospatial Training Dataset
The NWPU VHR-10 dataset (
[Cheng et al., 2014a](https://www.sciencedirect.com/science/article/pii/S0924271616300144#b0215)
) is a very high resolution (VHR) aerial imagery dataset that consists of 800 total images. The dataset has has ten classes of labeled objects: 1. airplane(757), 2. ship(302), 3. storage tank(655), 4. baseball diamond(390), 5. tennis court(524), 6. basketball court(159), 7. ground track field(163), 8. harbor(224), 9. bridges(124), and 10. vehicle(477). Labels were manually annotated with axis-aligned bounding boxes. 715 color images were acquired from Google Earth with the spatial resolution ranging from 0.5-m to 2-m, and 85 pansharpened color infrared (CIR) images were acquired from Vaihingen data with a spatial resolution of 0.08-m.

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/vhr_train1.png" width=450>
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/vhr_train2.png" width=550>

<br/>
<br/>
<br>

 

## Jupyter Notebook Example

I have pre-written python code in a Jupyter Notebook that will you show:

1. How to use an existing training dataset to fine-tune the Detecto model in order to detect objects from aerial imagery. 

2. How to output and assess the quality of the prediction model 

5. How to upload your fine-tuned model to [Hugging Face](https://huggingface.co/)

<br>

### Run the Jupyter Notebook in Google Colab
One option to run the notebook is in Google Colab. This is probably the easiest option to get started. Google provides you with a virtual machine with optional (but limited) GPU resources. [![Open Colab Notebook](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ua-datalab/Geospatial_Workshops/blob/main/notebooks/detecto_geospatial.ipynb)

<br>
<br>
<br>

## Object Detection Accuracy
Intersection over Union (IoU) is a measure that shows how well the prediction bounding box aligns with the ground truth box. It's one of the main metrics for evaluating the accuracy of object detection algorithms and helps distinguish between "correct detection" and "incorrect detection".

<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/iou1.png" width=450>
<img src="https://github.com/ua-datalab/Geospatial_Workshops/blob/main/images/iou2.png" width=550>

<br>
<br>
<br>

## Label Training Data Using Label Studio
Object labels need to be in an xml file using the PASCAL VOC format. Try [Label Studio](https://labelstudio.io) tool to create labels.

<br>
<br>

### Additional Datasets for Training
https://huggingface.co/datasets/satellite-image-deep-learning/SODA-A

