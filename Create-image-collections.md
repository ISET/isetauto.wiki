
TensorFlow has users place the collections of input images into a specific format that can be run through the tensor flow algorithms.  The code to convert images arranged in the [PascalVOC](http://host.robots.ox.ac.uk/pascal/VOC/) format to the TensorFlow format is provided in the object_detection repository of TensorFlow.  This was relatively easy because putting our synthetic images into the directory tree of the PascalVOC is relatively straightforward.  The next step - converting this directory tree of images into the TensorFlow records - is not trivial but can be done easily by relying on the script that TF provides.


