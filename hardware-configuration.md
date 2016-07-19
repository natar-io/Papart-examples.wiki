#Step 2: Hardware Configuration
## Create your own PapARt Hardware
If you are here, you have successfully tested each component of your PapART machine and installed the proper libraries!

**If you have a PapARt hardware, it is already set up**: go to [step 3](https://github.com/potioc/Papart-examples/wiki/calibration) to calibrate your PapART machine!

Go back to [step 1](https://github.com/potioc/Papart-examples/wiki/PapARt-installation) if one of your devices is not working properly.

## Calibration
The projector and the color camera have to be calibrated. For both of them, you can use the [ProCamCalib](https://github.com/bytedeco/procamcalib) software. We will calibrate them separately but the work can be done all at once.

### Camera

The camera set here is the one tracking markers and images. You could use the Kinect camera, however this is not recommended. The resolution used by the camera comes from the `calibration` (see above).
To set your camera, launch the sketch: `ContributedLibraries/Papart/calib/PCConfiguration`. 

### Screenshot of PCConfiguration
![](https://github.com/potioc/Papart-examples/blob/master/calibration.jpg)

### Projector

All projectors are supported, however your projection needs to be calibrated with [ProCamCalib](https://github.com/bytedeco/procamcalib). 
Once calibrated, you can set the calibration with: `calibration/PCConfiguration`

Press the `Load Calibration` button and select your projector, which will be in `saved/projection-xxx.yaml`. 

#### Camera

##### Linux
Choose any of the drivers below in the `video input type` column (OpenCV recommended) and click on the corresponding button on the left.
Then fill the input field with the appropriate text (in bold below).

* OpenCV: camera number. If the camera is located at `/dev/video0`, it will be camera **`0`**.
* Processing: camera name. If the camera is located at `/dev/video0`, it will be camera **`/dev/video0`**.
* OpenKinect, FlyCapture, Kinect2*: camera number. If only one camera is plugged it should be __`0`__.

Click on the **`Test the camera`** button: a popup displaying the video input should appear.
Press the **escape** key to close the window.

##### Windows

Same as Linux, except for Processing mode, you must get the name from: 

```
Processing -> File -> Examples -> Contributed Libraries -> Video -> Capture -> GettingStartedCapture.  
```
Then copy manually the exact name, as copy and paste is not working. 

#### Set the calibration

#### Creating your own Camera Calibration
You can create your own camera calibrations using [ProCamCalib](https://github.com/bytedeco/procamcalib). 
Clone ProCamCalib. ProCamCalib allows you to calibrate your camera using a printed sheet of markers and comparing distances between pixels and centimeters. You can have a detailed explanation on how to use ProCamCalib [here]:(https://github.com/bytedeco/procamcalib).

You will have to print the file `sketchbook/libraries/PapARt/data/procamcalib/board.svg` (A3 size).

Launch ProCamCalib.
Go to `Settings > Load...` and load the file `sketchbook/libraries/PapARt/data/procamcalib/settings.pcc`.

Click on `projector` in the left panel ; on the right change quantity to 0 (as we just want to calibrate the camera) and press `enter` to save.

In the left panel, go to `Cameras > CameraX` where X is the number of your camera. In the right panel select `OpenCV` as a `FrameGrabber`.

Put the printed sheet in front of the camera, on a planar surface.
Press the PLAY button. A popup should open and display the camera feed.
Each marker should have a symbol on it. The application takes automatically pictures to calibrate the camera, so you just have to move the sheet of paper in different positions.

Your camera is properly calibrated!


#### Using an existing Camera Calibration

Press the `load calibration` button and select the calibration that contains your camera name. It should be in `saved/camera-XXX.yaml`. 

Test your camera with the `Test the camera` button. 


### Depth Camera

You can select your depth camera in `calibration/PCConfiguration`.

* The Kinect xbox360 is working.
* Partial support of Kinect Xbox One.  thanks to [Jfrey](https://github.com/jfrey-xx/libfreenect2)

Please select the Kinect360, if only one is plugged set the number to `0`. We consider all the Kinect to 
be the same, so there is no button to load the calibration. 

### Calibration

After setting your hardware, there are a few steps to get the system working. You can do different calibrations
depending on your hardware, they are listed on the [[calibration]] page. 
