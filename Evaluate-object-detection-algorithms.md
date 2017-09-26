
How to run the object_detection algorithms on the TensorFlow records.

### Setup

To run an algorithm we need to specify the 'proto' files that define the network architecture, the input TF records, the type of metric,and the location to place the outputs.  These are established using configuration files, such as the ones [in this directory](https://github.com/scienstanford/models/tree/master/object_detection/samples/configs).

You can specify all of the configurations in one file, or you can specify the different components in different files.

### Example

The configuration files for the NN_camera_generalization [network are here]
(https://github.com/scienstanford/NN_Camera_Generalization/tree/master/Code/Evaluations/Networks).  There are additional configuration files for 
For example, to evaluate the algorithm RCNN
