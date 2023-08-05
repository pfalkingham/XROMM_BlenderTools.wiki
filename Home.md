Welcome to XROMM Blender Tools. 

This wiki will provide an overview of the tools available, and how to use them.
XROMM Blender tools were written by [Peter Falkingham](https://wwww.peterfalkingham.com), and aim to replicate (a subset of the) functionality of [XROMM Maya Tools](https://bitbucket.org/xromm/xromm_mayatools/src/master/) by [Dave Baier](https://biology.providence.edu/faculty-members/david-baier/).


## Contents
1. [Installation](#installation)
1. [Importing cameras and image planes](#importing-cameras-and-image-planes)
1. [Importing objects](#importing-objects)
1. [Applying rigid body transformations](#applying-rigid-body-transformations)
1. Creating Axes
1. Measuring relative motion
1. Exporting Data
1. Creating CT markers - vAVG
1. Exporting CT markers
1. Interoperability of scenes between Blender and Maya


***


### Installation

Download the latest zip file from the [releases page](https://github.com/pfalkingham/XROMM_BlenderTools/releases).  In Blender, go to Edit -> preferences -> add-ons and then install from zip. It should appear in the add-ons list, and be ticked:

![image](https://github.com/pfalkingham/XROMM_BlenderTools/assets/13521536/11871621-5730-423d-a7cd-cf5f88c0d566)

If installed correctly, an XROMM tab while appear on the right of the viewport:

![image](https://github.com/pfalkingham/XROMM_BlenderTools/assets/13521536/38e82712-2ff1-4cb6-896e-6ff3cdd1981a)



### Importing Cameras and Image Planes


### Importing Objects

XROMM Maya tools included an option for importing objs via the imp tool.  In XROMM Blender tools we rely on the native obj import to bring meshes in.  File -> Import, select file type, then select file.


### Applying rigid body transformations