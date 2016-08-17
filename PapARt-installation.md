#Step 1: PapART installation
# Linux guide. 

## Hardware requirements

In this guide we use specific hardware: 

- Microsoft Kinect Xbox 360.
- Sony Playstation Eye. 
- ASUS B1MR

We guess that you have linux installed, a recent computer with graphics driver working. 

If you don't have this specific hardware, you can do all the steps and then follow the [[hardware creation]] page. 

## Hardware installation
First of all, you have to check if every component is working properly.

###Camera
The webcam should be working out of the box. Once it is properly plugged in, you must **test your camera**: to do this you can use `VLC` or `guvcview`. 

```
$ vlc v4l2:///dev/video0
or 
$ guvcview --device=/dev/video0 --resolution=640x480
```
The camera is working properly if the image is clear and smooth. The ideal resolution is 640*480.

###DepthCamera
The kinect must be installed following the official [openKinect guide](https://openkinect.org/wiki/Getting_Started). 
If you are on ubuntu or arch linux it is available through the package system: 

```
$ sudo apt-get install freenect   # on Debian / Ubuntu 
 or 
$ sudo yaourt -S aur/libfreenect  # On Arch / Manjaro
 or yaourt libfreenect # and pick package #2
``` 

Note: if you are on ArchLinux, add this to your ..

Edit the /etc/default/grub file and change the GRUB_CMDLINE_LINUX_DEFAULT line to add the usbcore.autosuspend=-1 option:
```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash usbcore.autosuspend=-1"
```

After save the file, update grub:

```
sudo update-grub
```

Then **test your kinect**: 
```
$ freenect-glview 
```

**Important**: you should test depth and color camera at the same time ie you see both of the video feeds.

###Projector
The projector is a screen and it should also be instantly working.
Start your projector to check if it's working properly. We recommand to set your projector as a **second screen** (on the right of your computer screen for example).

**Important**: The resolution used by the projector should be the one set in the calibration file => go see step 2.

**Important**: if you are using a computer screen and a projector, please note that the Processing applications can be launched only on projector by modifying this line in the `settings()` method:

```
fullScreen(P3D, 2);
```

if the projector is set as a second screen.

## Processing installation

Download our custom Processing version [here](https://github.com/poqudrof/processing/releases/tag/3.1.2-papart) : [direct link](https://github.com/poqudrof/processing/releases/download/3.1.2-papart/linux.zip). 

Install processing, to do so just unpack the archive to your home folder. We assume processing is installed here: `~/processing`. 

Test Processing: 

```
$ ~/processing/processing
``` 

## Libraries installation

Launch Processing, in the menu `Sketch`  select **import library** > **add library...** and install these libraries: 
* PeasyCam (included in utility-libraries.zip bellow)
* Video

In addition to these libraries you must install [manually](https://github.com/processing/processing/wiki/How-to-Install-a-Contributed-Library): 

* OpenCV: [linux.zip](http://jiii.fr/papart/libraries/javacv-linux-x86_64.zip)
* [Utility-libraries.zip](http://jiii.fr/papart/libraries/libraries.zip), which includes: [toxiclibs](http://toxiclibs.org/), [skatolo](https://github.com/poqudrof/Skatolo), [guiModes](https://github.com/poqudrof/guiModes), [reflections](https://github.com/ronmamo/reflections), [ProcessingTUIO](https://github.com/poqudrof/ProcessingTUIO). 
* [PapARt.tgz](http://jiii.fr/papart/libraries/papart/PapARt-16-07-04-17-51.tgz)

## Testing

Start processing, and select: File -> Examples. In the pop-up window, go to:  `Contributed Libraries/PapARt/papart-examples/Camera/SeeThroughOnePaper` and run the sketch. 

If you have the correct hardware and followed the previous steps without errors you can try all of the examples 
and apps. They are listed in this [dedicated github repository](https://github.com/potioc/Papart-examples).  

## Next
Go to [step 2](https://github.com/potioc/Papart-examples/wiki/hardware-configuration) to configure your hardware!

# Windows 

Not supported in this tutorial. 

# MacOS

Not supported in this tutorial. 