Welcome to XROMM Blender Tools. 

This wiki will provide an overview of the tools available, and how to use them.
XROMM Blender tools were written by [Peter Falkingham](https://wwww.peterfalkingham.com), and aim to replicate (a subset of the) functionality of [XROMM Maya Tools](https://bitbucket.org/xromm/xromm_mayatools/src/master/) by [Dave Baier](https://biology.providence.edu/faculty-members/david-baier/).


## Contents
1. [Installation](#installation)
1. [Importing cameras and image planes](#importing-cameras-and-image-planes)
1. [Importing objects](#importing-objects)
1. [Applying rigid body transformations](#applying-rigid-body-transformations)
1. [Creating Axes](#creating-axes)
1. Measuring relative motion
1. Exporting Data
1. Creating CT markers - vAVG
1. Exporting CT markers
1. Interoperability of scenes between Blender and Maya


***


### Installation [(_Top_)](#contents)

Download the latest zip file from the [releases page](https://github.com/pfalkingham/XROMM_BlenderTools/releases).  In Blender, go to Edit -> preferences -> add-ons and then install from zip. It should appear in the add-ons list, and be ticked:

![image](https://github.com/pfalkingham/XROMM_BlenderTools/assets/13521536/11871621-5730-423d-a7cd-cf5f88c0d566)

If installed correctly, an XROMM tab while appear on the right of the viewport:

![image](https://github.com/pfalkingham/XROMM_BlenderTools/assets/13521536/38e82712-2ff1-4cb6-896e-6ff3cdd1981a)

***

### Importing Cameras and Image Planes [(_Top_)](#contents)

XROMM Blender tools currently only works on the MayaCamv2 exported from XMALab.  v1 support is unlikely to be implemented, having been superseded by v2.

Having exported maya cam files from XMALab, select the file in the XCam tab.  If you exported undistorted images from XMALab, you can select the first of these, and tick 'image sequence?'.  You can also load a single image (e.g. of the calibration cube), or a movie file (AVI, MP4, etc).

![image](https://github.com/pfalkingham/XROMM_BlenderTools/assets/13521536/ea0cefad-4dc2-4091-86b2-e6e577a4fbb8)

You should also name your camera.  Note that if the name already exists, blender will append .001 (then .002, .003, etc).

You'll need to turn on viewport shading to see the textured image plane.

![image](https://github.com/pfalkingham/XROMM_BlenderTools/assets/13521536/09ff5b66-3cb5-4244-a3d2-6b90f73a5030)

Note that a relationship line appears between the camera and image plane (this can be turned off in overlay options).

The image plane can be moved only parallel to the camera, and should scale such that it covers a constant field of view:

![cameramove](https://github.com/pfalkingham/XROMM_BlenderTools/assets/13521536/e8e8011a-a8ad-4a46-b53a-7d6a9df784df)

To view through an xcam, open the sidebar, go to the 'view' tab, and set the active camera to the camera of your choice.  You'll then view through active camera to use that camera as is.  To replicate the PSTR tool from XROMM Maya Tools, just untick 'lock camera to 3D view', and you can then pan and dolly without affecting the camera/image plane alignment:

![image](https://github.com/pfalkingham/XROMM_BlenderTools/assets/13521536/b4794f0c-36e1-42be-9225-863e931bfddb)


***

### Importing Objects [(_Top_)](#contents)

XROMM Maya tools included an option for importing objs via the imp tool.  In XROMM Blender tools we rely on the native obj import to bring meshes in.  File -> Import, select file type, then select file.

***

### Applying rigid body transformations [(_Top_)](#contents)

Select the object you want to apply rigid body transformations to, in the image below that's the cranium, then in the XROMM sidebar, expand the 'Import XYZ or motion Data' tab and select the rigid body transformation file exported from XMALab, and click 'Import Data to Selected Object':

![image](https://github.com/pfalkingham/XROMM_BlenderTools/assets/13521536/10464821-699c-4ebf-8f0f-ca66e095cc11)

Note that unlike XROMM Maya Tools, this is almost instant, and does not play through the timeline, nor does it set the timeline to the number of animation frames.

If you want to set transparancy whilst using Viewport shading or EEVEE renderer, you need to set the Alpha of the material, but also enable backface Culling and set Blend Mode to 'Alpha Blend' for that material:
![image](https://github.com/pfalkingham/XROMM_BlenderTools/assets/13521536/ea5822c9-f035-4d92-b6c6-c2a3269af1d2)

***

### Creating Axes [(_Top_)](#contents)

Under the 'Axes and Rel Motion' panel, there are two options for creating axes, with or without locators.  This follows the same workflow as XROMM Maya Tools.
