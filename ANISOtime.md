ANISOtime is a utility package mainly to compute travel time in a laterally homogeneous, transversely isotropic (TI), spherically symmetric medium, is bundled in [Kibrary](Kibrary).

#INSTALLATION
If you have *Kibrary* in your CLASSPATH, you then have access to *ANISOtime*.
If you do not have *Kibrary*, please see [here](https://github.com/kensuke1984/Kibrary#installation).

#Velocity model
ANISOtime includes some well-known velocity structures, such as:  
[PREM](http://ds.iris.edu/ds/products/emc-prem/)  
[AK135](http://ds.iris.edu/ds/products/emc-ak135-f/)  

Isotropic PREM [(Dziewonski and Anderson, 1981)](http://www.sciencedirect.com/science/article/pii/0031920181900467) is also included.


#USAGE
##GUI
If you want to use *ANISOtime* in its GUI mode, execute *ANISOtime* as below:
``` bash
java io.github.kensuke1984.anisotime.ANISOtime
```

##CLI
When you add arguments in the command of the above execution for the GUI mode,
it works as CLI.

For instance, if you want to see the usage, you can execute as below:
``` bash
java io.github.kensuke1984.anisotime.ANISOtime -help
```