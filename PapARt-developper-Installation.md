## Notes on development

To follow these guides, you must be a Potioc team member (consequently have the papart login/password), and 
we suppose you have access to the continous integration from Inria and the inria forge. 

The library can be compiled online on inria [Continous Integration](https://ci.inria.fr/) tool. 

### Continous Integration

The project name is Papart, you can start compilation from Jenkins. The library is compressed into 
one file and available on [this page](http://jiii.fr/papart/libraries/papart/). 

### Downloading the sources

You need to have access to the Inria forge to get the project, then select download sources, it should look like this:

```
git clone git+ssh://login@scm.gforge.inria.fr/gitroot/papart/papart.git 
```

### Compilation

In the downloaded folder, go to the project folder and compile it: 
```
$ cd papart/papart
$ mvn install
```

Once it is installed, you can create the library
``` 
cd .. 
sh createRedist.sh
```

When it is finished you have a `PapARt.tgz` file in your repository. If anything failed, please file an issue here, 
or directly by email. 