

## Linux

### Open source drivers, stream to video4linux. 

We created a [binary release](https://github.com/poqudrof/libfreenect2/releases/tag/0.9.0) for ease of use. 
It is compiled for linux x86_64 with Arch linux.  

You can get the [source](https://github.com/poqudrof/libfreenect2/tree/wip-k22v4l) and compile it yourself. 
Please follow the guide to set the udev rules as explained in the Linux part of the [official readme](https://github.com/OpenKinect/libfreenect2). 

### How to use. 

0. Extract an install the k22v4l and set the rules as stated above. 
1. Plug the Kinect. 
2. Run ./bin/k22v4l. A pop-up will appear with nothing inside, that's normal.
3. Check the RGB stream (`/dev/video0`), with guvcview, VLC, or any Video4Linux reader. It it does not work, check the 
readme, check that everything is plugged, check if you have problems with `usb-autosuspend` or `usbfs` memory. 
4. Configure your camera in PCConfiguration:   
  * Camera input: `Kinect2RGB`. Camera description `0`, Load the calibration: `saved/camera-kinect2-rgb`. Then save as default.
  * Kinect input: `Kinect One. Kinect description `0`. Then save as default. 
5. Set the stereo extrinsics with  `calibration/all`, remember to save them. 
6. Try the `DepthCamera/DepthVisualization` example. 

Once these steps are done, and everything looks good you are all set, and you can use it. 

Please file an issue if anything fails. 

