# PapARt calibration

This guide does not cover intrinsic (optical) camera, or projector calibration, it is for extrinsic 
purposes (relative to each other).  

This guide is sorted by hardware, just like the examples. 

* Debug: No calibration needed, no camera nor Kinect. 
* Camera: any webcam. 
* Depth Camera: a Kinect xbox360. 
* Projection2D: a Kinect and a projector or a screen. 
* ProCamKinect: a camera, a Kinect and projector, all of the are calibrated and set with the [[hardware configuration]] guide. **If you have a PapARt hardware, it is already set up.**

## Camera

No specific calibration to do here, be sure to use the proper calibration file though. 

## Depth Camera and Projection2D

The calibration sets a 3D Plane and a 3D zone to track fingers and objects. 
You must use the [PlaneSetCalibration](https://github.com/potioc/Papart-examples/tree/master/papart-examples/DepthCamera/PlaneSetCalibration) example to create them. 

If you use a screen (physical or projected) you can set the corners 