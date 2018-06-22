# Installation

We use network models from the tensorflow site, and particularly sub-directory 'object_detection'.  When we use models from that project we cite

```
Speed/accuracy trade-offs for modern convolutional object detectors.
Huang J, Rathod V, Sun C, Zhu M, Korattikara A, 
  Fathi A, Fischer I, Wojna Z, Song Y, Guadarrama S, Murphy K
CVPR 2017
```

We are installing access to these Tensorflow methods within [isetcloud](https://github.com/iset/isetcloud/wiki), though originally HB did it differently (see below).

## Protoc issue

We had to have protoc version 3.3.0 installed on gray for the object_detection code to run.  The issue and solution is described here.

    https://github.com/tensorflow/models/issues/1834

On gray, we moved the installed protoc to protoc-2.5.0 and made protoc a link to protoc_3.3/bin/protoc.

### Notes
HB uses the object methods in the TensorFlow site to evaluate different sensors. He [forked the TensorFlowModels repository](https://github.com/scienstanford/models).  The fork has two changes to run with our project. 

* The first is an added .py script to generate tfRecord files for our data sets.  
* The second was to [modify a function](https://github.com/scienstanford/models/commit/df58179ebcd74163b81b295cc31cb30f3cbb65f9#diff-09e32bb713818b5f66d42726a4f0f173) to output object predictions in a JSON file.

The installation instructions for object_detection repository [can be found here](https://github.com/scienstanford/models/blob/master/object_detection/g3doc/installation.md).  There are a large number of pip installs to get this set up, but we are now doing this on GCP using vistalab VM. HB did these on gray.


