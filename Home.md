Welcome to the NN_Camera_Generalization wiki!

This project is to ...

This wiki describes our experience in (a) creating the training data, (b) train the networks, and (c) test the network.

At this point HB has rendered a lot of OIs (sensor irradiance) data.  He converts from irradiance to camera RGB and those data are stored in /usr/share/wandell/users/shun/*.  One thing we should keep here are the scripts that HB used to convert the OI to the RGBs.  Each script takes about XXX time to run on the 2500 training images.

We need the functions that went and simulated the OI somehow.  These are connected to RenderToolbox4 and RTBScenes.  Maybe we should move the RTBScene functions here.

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

## Neural network approaches

We are going to stick with TensorFlow and figure out the simple ways to script it using Keras???

TensorFlow is installed on gray, so that's good.



