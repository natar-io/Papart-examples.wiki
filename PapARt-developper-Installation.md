## Notes on development

To follow these guides, you must be a Potioc team member (consequently have the papart login/password), and 
we suppose you have access to the continous integration from Inria and the inria forge. 

The library can be compiled online on inria [Continous Integration](https://ci.inria.fr/) tool. 

### Solution1: Continous Integration

The project name is Papart, you can start compilation from Jenkins. The library is compressed into 
one file and available on [this page](http://jiii.fr/papart/libraries/papart/). 

### Solution2: Downloading the sources

You need to have access to the Inria forge to get the project, then select download sources, it should look like this:

```
git clone git+ssh://login@scm.gforge.inria.fr/gitroot/papart/papart.git 
```

You also need to install a few dependencies: Java8 JDK, and Maven.

#### Compilation

In the downloaded folder, go to the project folder and compile it: 
```
$ cd papart/papart
$ mvn install
```

Note: you must be connected to internet to compile the project. Maven fetches dependencies online. 

#### Building the library

``` 
cd .. 
sh createRedist.sh
```

When it is finished you have a `PapARt.tgz` file in your repository similar to the ones found on the [outpout of the ci](http://jiii.fr/papart/libraries/papart/). If anything failed, please file an issue here, 
or directly by email. 