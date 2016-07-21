#Step 3: PapARt calibration

This guide does not cover intrinsic (optical) camera, or projector calibration, it is for extrinsic 
purposes (relative to each other). 

__Important: if you are changing or modifying your hardware: go back step 2.__

__If you are moving or reorienting the components you already have, please follow the instructions in this guide.__

This guide is sorted by hardware, just like the examples. 

* Debug: No calibration needed, no camera nor Kinect. 
* Camera: any webcam. 
* Depth Camera: a Kinect xbox360. 
* Projection2D: a Kinect and a projector or a screen. 
* ProCamKinect: a camera, a Kinect and projector, they all are calibrated and set with the [[hardware configuration]] guide. **If you have a PapARt hardware, it is already set up.**

## Camera

No specific calibration to do here, be sure to use the proper calibration file though (see Step 2). 

## Depth Camera and Projection2D

The calibration sets a 3D Plane and a 3D zone to track fingers and objects. 
You must use the [PlaneSetCalibration](https://github.com/potioc/Papart-examples/tree/master/papart-examples/DepthCamera/PlaneSetCalibration) application to calibrate your kinect.

Once you have saved your calibration, you can test your kinect calibration with the [TouchScreen](https://github.com/potioc/Papart-examples/tree/master/papart-examples/DepthCamera/TouchScreen) (papart-examples > DepthCamera) example. 

## ProCamKinect

Launch the [TouchAR](https://github.com/potioc/Papart-examples/tree/master/papart-examples/ProCamKinect/TouchAR) example and then press `c` to start the calibration process. Your screen will go black, and the projector will show 
only its four corners. 

![Screenshot](https://github.com/potioc/Papart-examples/blob/master/papart-examples/ProCamKinect/TouchAR/touchARCalibration.png)

### 1. Press 'c', and set the corners of the projection using mouse and arrows. Press "validate" and "save" buttons.

### 2. Place the calibration board 
(`big-calib.svg`). 

### 3. Take 3 ~ 6 poses with the 'a' key. 
Then press the "calibrate procam" button

### 4. Test your calibration by pressing escape and replace the standard board (A3-small1.svg).
