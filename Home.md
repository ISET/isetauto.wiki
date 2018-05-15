
This project aims to assess the impact optics and sensor parameters on neural network object classification. More specifically, we wish to determine how well machine-learning algorithms (mainly convolutional networks) generalize for different types of cameras. The camera variations include lenses, CFAs and other design possibilities.

This repository includes the work we are doing to produce realistic driving scenes (see https://github.com/ISET/iset3d) and that are acquired with a variety of camera designs (see https://github.com/ISET/isetcam). We use the data from multiple camera designs to evaluate how well trained object detection networks generalize across camera designs.

Over time, the repository will contain the analyses from multiple papers on this topic. This repository will depend on the isetcam, iset3d and isetcloud repositories. In some instances, we may also depend on the RenderToolbox4 repository.

We iset3d and isetcam to create test sensor data. We used object detection networks from Google's TensorFlow project and compared performance from images created using different parameters for the optics and sensors.

More information can be found in https://github.com/ISET/isetauto/blob/master/README.md  

We will organize the wiki pages and incorporate much of what is in the README.md file here.

The details below should be put in separate wiki pages

The Assets and Renderings are currently stored in  /share/wandell/data/NN_Camera_Generalization  

Within the Rendering directory we have MultiObject-Pinhole resources.  These files are described in more detail below.  They should be described in the Data Storage wiki page as well.

One thing we should keep here are the scripts that HB used to convert the OI to the RGBs.  Each script takes about XXX time to run on the 2500 training images.

## Creating simulated scenes

* The assets and scene are produced from CG Trader and various other sources.
* We convert the scene and assets into a format that can be read by PBRT using RenderToolbox4 (slowish)
* We use the modified PBRT to produce sensor irradiance image (includes lens description)
* We use ISET to produce simulated sensor values for training and testing


## Current sensor models.

* fullRGB simulates as if we had three colors at every pixel
* sRGB    is sRGB
* linearRGB is its name
* rawSensor is the Bayer pattern at the sensor (linear form)
* Demosaicking was implemented using bilinear, and then there are several JPEG compression levels.

Demosaicking algorithms that could be compared.  

Noise removal algorithms 

Optics is on the list; pinhole, lens, light fields

Gamma is on the list

Illumination transforms ... how do we generalize across illuminations

Dynamic range issues

## Data management

We store all the data on our server (gray). The main directory with project related data is `/share/wandell/data/NN_Camera_Generalization`. This directory is meant to be used as 'long-term' storage
it is very expensive (i.e.) slow to access.

This directory contains the following sub-directories
* **Assets** contains 3D models (meshes, textures, materials), each model is in it's own sub-directory.
* **Renderings** contains working folders produces by RenderToolbox4 for different recipes. These primarily contain simulated, multispectral sensor irradiance.
* **Images** contains images produced by camera models from the irradiance data stored in `Renderings`.

Any computation that requires repetitive access to data (such as neural network training) should copy the relevant data to `/scratch` directory. This is a local, 1T SSD drive which reads and writes data very efficiently.

## Neural network approaches

We are going to stick with TensorFlow and figure out the simple ways to script it using Keras???

TensorFlow is installed on gray, so that's good.  There is another page describing more about the TensorFlow object_detection methods.

Shun used 
 * [YOLO at github](https://github.com/gliese581gg/YOLO_tensorflow/blob/master/YOLO_small_tf.py)
 * [Another YOLO](https://github.com/nilboy/tensorflow-yolo) 
 * [Single Shot Detection,SSD](https://github.com/georgesung/ssd_tensorflow_traffic_sign_detection)
 * [Another SSD](https://github.com/seann999/ssd_tensorflow)
 * [YASSD](https://github.com/balancap/SSD-Tensorflow)



