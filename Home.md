### Definitions

PapARt stands for PAPer Augmented Reality Toolkit. 

## Quick start links

### How to install and launch the PapARt hardware? [go here!](https://github.com/potioc/Papart-examples/wiki/PapARt-installation)

### Install the library and the dependencies: [[quick start webcam]].

## Requirements

PapARt should work on any computer using Linux, Windows or OSX. There are no formal requirements for the library to work. However if you want to use the full library you must have specific hardware. Here is how it works: 

#### Camera

If your webcam work with another program, it will work with PapARt. We also support additional cameras such as PointGrey cameras, Kinect, Kinect2 (experimental), and RealSense Camera. You can even use a part of your screen as a camera !

#### DepthCamera

You should have a Kinect, Kinect2 or a camera compatible with the Intel RealSense SDK. We only work with the open source drivers for now. If you have a Kinect2 you must also have the Kinect for Windows kit to plug it with a usb cable. 

The calibration is made with [DepthCamera/calibration/PlaneSetCalibration](https://github.com/poqudrof/Papart-examples/tree/master/papart-examples/DepthCamera/calibration/PlaneSetCalibration).

#### Projection2D 

In addition to your DepthCamera, you must have a projector. These examples showcase 2D projection, i.e. the projection surface is a plane such as a table or a wall. The projector does not need to be calibrated. 
  
The calibration is made with [DepthCamera/calibration/PlaneSetCalibration](https://github.com/poqudrof/Papart-examples/tree/master/papart-examples/DepthCamera/calibration/PlaneSetCalibration).

#### ProCamKinect

You have a projector and a depth camera, and eventually a third camera for tracking. All of the components are calibrated, this configuration is also called “PapARt Hardware”. 

The calibration is made with [TouchAR](https://github.com/poqudrof/Papart-examples/tree/realsense/papart-examples/ProCamKinect/TouchAR). 

## going further 

The generated documentation is there: [javadoc](http://jiii.fr/papart/papart/javadoc/) and the repository for the [Papart project](https://github.com/poqudrof/Papart)