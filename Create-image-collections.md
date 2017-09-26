
TensorFlow algorithms take input images in a specific format that has a sophisticated form.  Once in this format, the imagest can be run through the tensor flow algorithms.  

The TensorFlow team provides code to convert images, labels and some text files that are arranged in the [PascalVOC](http://host.robots.ox.ac.uk/pascal/VOC/) format to the TensorFlow format. HB found the PasclVOC format easier to implement for our synthetic images. So he used that format and [then modified a script](https://github.com/scienstanford/models/commit/3aed44eae788f8702c1b6da4abf59eb2d7004506) provided by the TensorFlow object_detection team to convert the data into TensorFlow records.




