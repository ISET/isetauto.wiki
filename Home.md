Welcome to the NN_Camera_Generalization wiki!

This project is to ...

This wiki describes our experience in (a) creating the training data, (b) train the networks, and (c) test the network.

At this point HB has rendered a lot of OIs (sensor irradiance) data.  He converts from irradiance to camera RGB and those data are stored in /usr/share/wandell/users/shun/*.  One thing we should keep here are the scripts that HB used to convert the OI to the RGBs.  Each script takes about XXX time to run on the 2500 training images.

We need the functions that went and simulated the OI somehow.  These are connected to RenderToolbox4 and RTBScenes.  Maybe we should move the RTBScene functions here.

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

* The scenes and assets are stored on /share (which is backed up, but a bit slow).
* OI data will be on /share and stay there
* We convert the OI data to RGB images using functions in this repository.
* The converted RGB data do stay on share, but 
* When we run calculations, we copy them onto the SSD (/scratch) drive because that's faster
* HB converts the RGB training data into the faster unified binary that TF likes to use for further speed.

## Neural network approaches

We are going to stick with TensorFlow and figure out the simple ways to script it using Keras???

TensorFlow is installed on gray, so that's good.

Shun used 
 * [YOLO at github](https://github.com/gliese581gg/YOLO_tensorflow/blob/master/YOLO_small_tf.py)
 * [Another YOLO](https://github.com/nilboy/tensorflow-yolo) 
 * [Single Shot Detection,SSD](https://github.com/georgesung/ssd_tensorflow_traffic_sign_detection)
 * [Another SSD](https://github.com/seann999/ssd_tensorflow)
 * [YASSD](https://github.com/balancap/SSD-Tensorflow)




