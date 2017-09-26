
TensorFlow algorithms take input images in a specific format that has a sophisticated form.  Once in this format, the imagest can be run through the tensor flow algorithms.  

The TensorFlow team provides code to convert images, labels and some text files that are arranged in the [PascalVOC](http://host.robots.ox.ac.uk/pascal/VOC/) format to the TensorFlow format. HB found the PasclVOC format easier to implement for our synthetic images. So he used that format and [then modified a script](https://github.com/scienstanford/models/commit/3aed44eae788f8702c1b6da4abf59eb2d7004506) provided by the TensorFlow object_detection team to convert the data into TensorFlow records.

## Rendering images from sensor irradiance data

Suppose you have run PBRT, you have a long list of irradiance images, and you would like to convert them into a data set for the object detection routine.  The final output of this process will be a set of files and labels in Pascal VOC format that can be converted to TensorFlow records and then analyzed using the object_detection tools

### Irradiance data to labeled images

PBRT produces the irradiance (or radiance) data and pixel-level object-instance label files.
 
Load the OI data, pick a sensor model, and generate the images. The outputs can be either PNG or JPEG files. See the script ....

Create the image label the images by running a function that inputs the label files and outputs the bounding boxes. 

These steps result in images and label files arranged in a Pascal VOC directory structure.

### Generate the TF records

Run the script ... on the Pascal VOC directory.





