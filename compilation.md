## Notes on development

The development is now public (since September 2016), the source code is located available here: https://github.com/poqudrof/PapARt . 

## Compilation

### Dependencies

You also need to install a few dependencies: Java8 JDK (sun recommanded), and Maven.

### Download the projets : 

* [SVGExtended](https://github.com/poqudrof/SVGExtended/archive/master.zip) website: https://github.com/poqudrof/SVGExtended
* [PapARt](https://github.com/poqudrof/PapARt/archive/master.zip) website: https://github.com/poqudrof/PapARt

For each project: 

In the downloaded folder, go to the project folder and compile it: 
``` bash
$ cd papart/papart
$ mvn install
$ ./createRedist.sh
```

Note: you must be connected to internet to compile the project. Maven fetches dependencies online. 
If it fails, please file an [issue](https://github.com/poqudrof/PapARt/issues). 

### Run in Processing

For each library, it will create a `name.tar.gz` archive which you can unpack to your `sketchbook/libraries` folder. 

You **must** also download and install the [dependencies](http://jiii.fr/papart/libraries/libs-0.7.tgz) to run the PapARt examples. 


## TODO: 
* Publish SVGExtended to Maven central or clojars. 
* Migrate to a new continous integration service. 