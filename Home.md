Welcome to the Kibrary wiki!
_Still editing if you have any comments, please feel free to contact [me](mailto:kensuke@earth.sinica.edu.tw)._
Here is [README](https://github.com/kensuke1984/Kibrary#kibrary).

# Kibrary
![version][version-image]
[![release] [release-image] ][release]
[ ![aLicense] [alicense-image] ] [alicense]
[ ![oLicense] [olicense-image] ] [olicense]
[![Java8][Java8-image]] [Java8] 

**Kibrary** is a libarary for *waveform inversion*

##Operations and Properties
Kibrary has a set of procedures for waveform inversion.
It consists of:
* io.github.kensuke1984.kibrary.dsminformation.SyntheticDSMInformationFileMaker
* b

Each procedure runs on each property file, which sample can be created by.
``` bash
% java io.github.kensuke1984.kibrary.Property
```
Once you have a property file, then you can
``` bash
% java io.github.kensuke1984.kibrary.Operation
```
 

##Observed waveform
Kibrary handles dataset in [seismic analysis code(SAC)](http://ds.iris.edu/files/sac-manual/) form, which is supported broadly in data management centers(DMC) all over the world, such as [IRIS](http://ds.iris.edu/ds/nodes/dmc/).
They will make a dataset according to a request you send to a DMC.
Kibrary supports extraction of SEED by [FDSN](http://www.fdsn.org/) and sending requests in [BREQ_FAST](http://ds.iris.edu/ds/nodes/dmc/manuals/breq_fast/)

##Synthetic waveform
Synthetic waveforms are supposed to be computed 
by <a href="http://www-solid.eps.s.u-tokyo.ac.jp/~dsm/software/software.htm" target="_blank">Direct Solution Method</a>

The latest source codes of the DSM which operate with MPI can be also found in my repositories [tipsv](https://github.com/kensuke1984/tipsv) and [tish](https://github.com/kensuke1984/tish).

###Information files for the DSM computation
``` bash
% java io.github.kensuke1984.kibrary.dsminformation.SyntheticDSMInformationFileMaker
# edit the created file
% java io.github.kensuke1984.kibrary.dsminformation.SyntheticDSMInformationFileMaker (the created file)
```






