![version][version-image]
[ ![release][release-image] ][release]
[ ![aLicense][alicense-image] ][alicense]
[ ![oLicense][olicense-image] ][olicense]
[ ![Java8][Java8-image] ][Java8] 


ANISOtime is a utility package mainly to compute travel time in a laterally homogeneous, transversely isotropic (TI), spherically symmetric medium, is bundled in [Kibrary](Kibrary).

# INSTALLATION
If you already have *Kibrary* installed, you then have access to *ANISOtime*.
If you do not have *Kibrary*, please see [here](https://github.com/kensuke1984/Kibrary#installation).
In case you prefer an instant use, please download [this](https://www.dropbox.com/s/5qej6jl5l7bkb6r/anisotime?dl=1).
Batch file for Windows can be downloaded [here](https://www.dropbox.com/s/xddzt0fg9bibvjr/anisotime.bat?dl=1).

For Windows users:

    // You can get this path when you drag and drop the file on the prompt.
    $ "/path/of/anisotime.bat" (options)



## Catalog

Catalogs for [velocity models](velocity-model) are prepared. Download an [archive](https://www.dropbox.com/s/l0w1abpfgn1ze38/piac.tar?dl=1) and extract it into ```KIBRARY_HOME/share```. When you have ```tar``` installed, you can extract as below

    tar xf pica.tar

There will be ```{prem|iprem|ak135}.cat```.
 In most cases, ```KIBRARY_HOME``` is created in ```HOME```.
If you are not sure where ```HOME``` is,

    java -cp /path/to/anisotime io.github.kensuke1984.kibrary.Environment

will tell you the location.


# Velocity model
*ANISOtime* includes the following well-known velocity structures:  
[PREM](http://ds.iris.edu/ds/products/emc-prem/)(prem)  
[AK135](http://ds.iris.edu/ds/products/emc-ak135-f/)(ak135)  
[Isotropic PREM](http://www.sciencedirect.com/science/article/pii/0031920181900467)(iprem)

Names in the parenthesis are to be used as a model name in CLI.

Hereinafter, ```~/.Kibrary/bin``` is assumed to be in PATH.

# USAGE
## GUI
If you want to use *ANISOtime* in its GUI mode, execute *ANISOtime* as below:
``` bash
anisotime
```

## CLI
When you add arguments in the command of the above execution for the GUI mode,
it works as CLI.

### Arguments
* -dec <arg> Number of decimal places for output.
* -deg <arg> Epicentral distance &Delta; [deg].
* -h <arg>   Depth of source [km] (default:0)
* -mod <arg> Structure (default:prem)
* -help Prints the usage. <u>This option has the highest priority.</u>
* -ph, --phase <arg> Seismic phases (default:P,PCP,PKiKP,S,ScS,SKiKS)
* -p <arg> Ray parameter
* -v, --version Shows information of the tool. <u>This option has the 2nd highest priority.</u>
* -SH Computes travel time for SH (default:SH)
* -SV Computes travel time for SV (default:SH)
* -dD <arg> Parameter for a catalog creation (dΔ).
* -dR <arg> Integral interval [km] (default:10.0)
* -eps  output path figure
* -o <arg> Directory for a record section. It must not exist before the launch.
* --delta  show only epicentral distances
* --rayp   show only ray parameters
* --time     show only travel times
* -rc, --read-catalog <arg> Path of a catalog for which travel times are computed.
* -rs, --record-section <arg>   start,end(,interval) [deg] Computes a table of a record section for the range.

  

For instance, if you want to see the usage, you can execute as below:
``` bash
anisotime -help
```

### Catalog creation
If you want to create a database of raypath set that shortens the time for travel time computation,
``` bash
anisotime -mod prem
```
it creates a catalog and the catalog is used from the next use.  
If you want to specify a catalog for the raypath computation:
``` bash
anisotime -rc /path/to/catalog -deg 60 -ph S
```

### Record section
If you want to create P and S wave record sections for an epicentral distance range ```start``` to ```end``` with interval ```interval``` and let the results in ```/path/to/out``` (must not exist before the launch),
```bash
anisotime -rs start,end,interval -ph P,S -mod prem -o /path/to/out
```
Without ```-o```, it shows the result in the standard output.



[release-image]:https://img.shields.io/badge/release-Limsa-pink.svg
[release]:https://finalfantasy.fandom.com/wiki/Limsa_Lominsa
[version-image]:https://img.shields.io/badge/version-1.3.1.4b-yellow.svg

[alicense-image]: http://img.shields.io/badge/license-Apache--2-blue.svg?style=flat
[alicense]: http://www.apache.org/licenses/LICENSE-2.0

[olicense-image]: http://img.shields.io/badge/license-Oracle-blue.svg?style=flat
[olicense]: http://www.oracle.com/technetwork/licenses/bsd-license-1835287.html


[Java8-image]:https://img.shields.io/badge/dependencies-JRE%208-brightgreen.svg
[Java8]:https://www.java.com/