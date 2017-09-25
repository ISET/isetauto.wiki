
Data are on gray/sni-vcs in /share/wandell/data/NN_Camera_Generalization


# Assets
3-D models of objects used in the simulation

# Rendering

## Car-Complete-Pinhole

Top level directories of the output files from the render toolbox working directory.  It is given a name according to the recipe and many things are put in the output working directory.

Assets are composed of multiple meshes

### resources/*
Contains the textures and resources needed to render a particular scene.

### scenes/*

The top level PBRT file (*.pbrt) makes reference to a lot of component files.  These component files are in the scenes directory.  The top level file is the one that has 'WorldAttributes' and 'Camera' and so forth.

We keep these because it is possible to run PBRT (V2) on these files to reproduce the scene.  We would not have to run the whole RenderToolbxo4 script.

These files are built when we convert from, say, the Assimp representation to the PBRT format.  So, we import the Blender data, convert them to Assimp, and then as we write out these files appear.  The *.pbrt file references them.

### renderings/PBRTCloud

PBRT produces a 

* <>.dat file that contains the multispectral data
* <>.txt file maps an integer (first column) to a specific mesh (second column), or a particular material name (2nd column)

The contents of the txt file are for meshes or materials depending on a parameter that you set in the PBRT flags.

The <>.mat is the matlab version of the <>.dat file.   RenderToolbox reads the dat file and adds some information to produce the .mat file.  In principle, you could write out the <>.dat file from the <>.mat file.




###
data<>.zip

## Multi-object



