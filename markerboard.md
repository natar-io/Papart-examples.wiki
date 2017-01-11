# Create your markerboard 

### Standard markerboard

Most of the example sketch uses a "default" markerboard, loaded like this: 
``` java 
 loadMarkerBoard(Papart.markerFolder + "A4-default.svg", 297, 210);
```

You can load a custom markerboard like in the [SolarSystem](https://github.com/poqudrof/Papart-examples/tree/master/apps/SolarSystem) application. These markerboard are created in [Inkscape](https://inkscape.org/en/), please install it if you don't have it. 

#### Design

You can include any markers from the ARToolkitPlusBCH markers listed there: https://github.com/poqudrof/PapARt/tree/master/markerGen/artoolkitPlus/bch 

These markers should have the same width and height, the tracking systems uses square markers.  
Each time you place a marker, you have to annotate it with its id. 
 
#### Annotation

If you include the marker `BchThin_0490.png` you will have to: 
1. Select it in Inkscape.
2. in the Menu select Object -> Object properties. 
3. Set the ID to `marker490` exactly.
4. Press the `Define` button, to save your modification. 

#### Testing

When the markerboard is done you can save the SVG file as `inkscape SVG` (by default in Inkscape), other 
format should work but they are not tested. Save it inside your sketch, usually we put them like this: `mySketch/data/markers/board1.svg` like in the SolarSystem mentionned before. 

Print your markerboard. Beware of the file format, if the document is in A4, print in A4 so that sizes are good.

Test in your sketch. 

#### Something is wrong ? 

Please check the SVG in the examples like in [SolarSystem](https://github.com/poqudrof/Papart-examples/tree/master/apps/SolarSystem). Be sure that your annotation are saved and correct. 

Still not sure ? Create an [issue](https://github.com/poqudrof/Papart-examples/issues) and let's discuss about it.

### Images as markerboard

Description to come... Example: https://github.com/poqudrof/Papart-examples/tree/master/papart-examples/Camera/ImageBasedTracking

### ARToolkitPlus configurations

Description to come... Example: https://github.com/poqudrof/Papart-examples/tree/master/papart-examples/Camera/Cube