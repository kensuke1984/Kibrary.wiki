![version][version-image]
[![release] [release-image] ][release]
[ ![aLicense] [alicense-image] ] [alicense]
[ ![oLicense] [olicense-image] ] [olicense]
[![Java8][Java8-image]] [Java8] 


ANISOtime is a utility package mainly to compute travel time in a laterally homogeneous, transversely isotropic (TI), spherically symmetric medium, is bundled in [Kibrary](Kibrary).

#INSTALLATION
If you have *Kibrary* in your CLASSPATH, you then have access to *ANISOtime*.
If you do not have *Kibrary*, please see [here](https://github.com/kensuke1984/Kibrary#installation).

#Velocity model
*ANISOtime* includes the following well-known velocity structures:  
[PREM](http://ds.iris.edu/ds/products/emc-prem/)(PREM)  
[AK135](http://ds.iris.edu/ds/products/emc-ak135-f/)(AK135)  
Isotropic PREM [(Dziewonski and Anderson, 1981)](http://www.sciencedirect.com/science/article/pii/0031920181900467)(iPREM)

Names in the parenthesis are to be used as a model name in CLI.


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

###Catalog creation
If you want to create a database of raypath set that shortens the time for travel time computation,
``` bash
java io.github.kensuke1984.anisotime.ANISOtime -mod PREM -cc /path/to/catalog
```
and you can consult the database for the raypath computation by
``` bash
java io.github.kensuke1984.anisotime.ANISOtime -rc /path/to/catalog -deg 60 -ph S
```





[release-image]:https://img.shields.io/badge/release-Tanazia-pink.svg
[release]:http://finalfantasy.wikia.com/wiki/Tavnazia
[version-image]:https://img.shields.io/badge/version-0.5b-yellow.svg

[alicense-image]: http://img.shields.io/badge/license-Apache--2-blue.svg?style=flat
[alicense]: http://www.apache.org/licenses/LICENSE-2.0

[olicense-image]: http://img.shields.io/badge/license-Oracle-blue.svg?style=flat
[olicense]: http://www.oracle.com/technetwork/licenses/bsd-license-1835287.html


[Java8-image]:https://img.shields.io/badge/dependencies-JRE%208-brightgreen.svg
[Java8]:https://www.java.com/