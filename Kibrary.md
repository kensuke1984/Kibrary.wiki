Welcome to the Kibrary wiki!
_Still editing if you have any comments, please feel free to contact [me](mailto:kensuke@earth.sinica.edu.tw)._
Here are [README](https://github.com/kensuke1984/Kibrary#kibrary) and [Javadoc](https://kensuke1984.github.io/Kibrary).

# Kibrary
![version][version-image]
[![release][release-image]][release]
[![aLicense][alicense-image]][alicense]
[![oLicense][olicense-image]][olicense]
[![Java8][Java8-image]][Java8] 

**Kibrary** is a libarary for *waveform inversion*. Wiki for **ANISOtime** is [here](ANISOtime).

## Installation
See [here](https://github.com/kensuke1984/Kibrary#installation)


## Operations and Properties
Kibrary has a set of procedures for waveform inversion.
It consists of:
* CheckerBoardTest
* DataRequestor
* DataSelection
* FilterDivider
* FirstHandler
* FujiStaticCorrection
* InformationFileMaker
* LetMeInvert
* ObservedSyntheticDatasetMaker
* Partial1DDatasetMaker
* PartialDatasetMaker
* RaypathDistribution
* SecondHandler
* SpcSAC
* SshDSMInformationFileMaker
* SyntheticDSMInformationFileMaker
* TakeuchiStaticCorrection
* TimewindowMaker

Each procedure runs on each property file, which sample can be created by.
``` bash
% kibrary_property
```
Once you have a property file, then you can
``` bash
% kibrary_operation
```
 

## Observed waveform
Kibrary handles dataset in [seismic analysis code(SAC)](http://ds.iris.edu/files/sac-manual/) form, which is supported broadly in data management centers(DMC) all over the world, such as [IRIS](http://ds.iris.edu/ds/nodes/dmc/).
They will make a dataset according to a request you send to a DMC.
Kibrary supports extraction of SEED by [FDSN](http://www.fdsn.org/) and sending requests in [BREQ_FAST](http://ds.iris.edu/ds/nodes/dmc/manuals/breq_fast/)

### Request  
Document under construction. Use DataRequestor.

### Unarchive by FirstHandler
FirstHandler unpacks the seed file.

## Synthetic waveform
Synthetic waveforms are supposed to be computed 
by <a href="http://www-solid.eps.s.u-tokyo.ac.jp/~dsm/software/software.htm" target="_blank">Direct Solution Method</a> (DSM)

The latest source codes of the DSM which operate with MPI can be also found in my repositories [tipsv](https://github.com/kensuke1984/tipsv) and [tish](https://github.com/kensuke1984/tish).

### Information files for the DSM computation
``` bash
% java io.github.kensuke1984.kibrary.dsminformation.SyntheticDSMInformationFileMaker
# edit the created file
% java io.github.kensuke1984.kibrary.dsminformation.SyntheticDSMInformationFileMaker (the created file)
```

### Create SAC file
You obtain spector files by [the computation](#synthetic-waveform) (tipsv, tish).
Suppose you have the output from the software, _abc.eventAPSV.spc_ and _abc.eventASH.spc_, under the current folder,
``` bash
%  java io.github.kensuke1984.kibrary.util.spc.SACMaker abc.eventAPSV.spc abc.eventASH.spc
```
then you will obtain _abc.eventA.Zs_, <i>abc.eventA.Rs</i> and _abc.eventA.Ts_.
If _eventA_ is found in the [Global CMT Catalogue](http://www.globalcmt.org/), 
some information is also included in the output SAC file.




### Source time function
Several source time functions are prepared for convolution.
* boxcar function  
![boxcar](http://mathurl.com/hfk3958.png)  
![boxcarFreq](http://mathurl.com/zqa4vxk.png)  
  
* triangle function  
![triangle](http://mathurl.com/h3n8rwv.png)  
![triangleFreq](http://mathurl.com/he3s852.png)  
  
* smoothed ramp function  
![ramp](http://mathurl.com/hc93r45.png)  
![rampFreq](http://mathurl.com/jxlzxd6.png)  
  
where &tau; is a half duration.

* SCARDEC solution
[SCARDEC Source Time Functions Databese](http://scardec.projects.sismo.ipgp.fr/) gives a database.

## Partial derivatives
Partial derivatives are obtained by several computation packages such as sshshi, which are not public please contact me if you need the software.

In Fuji _et al_. (2010), conversion of the partial derivatives with respect to &mu;<sub>0</sub> to q is written.
According to it, the class FujiConversion makes partial derivatives with respect to q (quality factor, &ne; Q<sub>&mu;</sub> but 1/Q<sub>&mu;</sub>)

## LetMeInvert
It conducts waveform inversion with standard configurations, you can slightly change some parameters.
* File of unknown parameters (unknownParameterListPath)  
  type location(radius for 1D, lat lon radius for 3D) weighting.  
  The weighting is used in the Kernel matrix computation.



## Digital filter
We install butterworth filters designed by Saito (1978, in Japanese). 斎藤正徳 第31巻(1978年)第4号
* Lowpass filter
* Highpass filter
* Bandpass filter
* Bandstop filter

## Checker board test
In order to conduct checker-board tests, we must create pseudo synthetics for a model.
Class java io.github.kensuke1984.kibrary.inversion.CheckerBoardTest.

## Monte Carlo Method
Utilities for an inversion by Monte Carlo method can be used.
Please see [here](monte-carlo)


## External applications supposed to be used
In the Kibrary, the below applications are supposed to be in PATH.
* [SAC](http://ds.iris.edu/ds/nodes/dmc/software/downloads/SAC/101-6a/)
* [GMT](http://gmt.soest.hawaii.edu/projects/gmt/wiki)
* [rdseed](https://ds.iris.edu/ds/nodes/dmc/manuals/rdseed/)
* [evalresp](http://ds.iris.edu/ds/nodes/dmc/software/downloads/evalresp/)












[release-image]:https://img.shields.io/badge/release-Titan-pink.svg
[release]:https://en.wikipedia.org/wiki/Titan_(mythology)
[version-image]:https://img.shields.io/badge/version-0.4.5-yellow.svg

[alicense-image]: http://img.shields.io/badge/license-Apache--2-blue.svg?style=flat
[alicense]: http://www.apache.org/licenses/LICENSE-2.0

[olicense-image]: http://img.shields.io/badge/license-Oracle-blue.svg?style=flat
[olicense]: http://www.oracle.com/technetwork/licenses/bsd-license-1835287.html

[ANISOtime]:http://www-solid.eps.s.u-tokyo.ac.jp/~dsm/anisotime.html

[Java8-image]:https://img.shields.io/badge/dependencies-JRE%208-brightgreen.svg
[Java8]:https://www.java.com/
[JRE8]:http://www.oracle.com/technetwork/java/javase/downloads/index.html
[gradlescript]:http://kensuke1984.github.io/build.gradle
[gradlew]:http://kensuke1984.github.io/gradlew.tar

[wiki]:https://github.com/kensuke1984/Kibrary/wiki
[mailto]:mailto:kensuke@earth.sinica.edu.tw
[javadoc]:https://kensuke1984.github.io/Kibrary

[cli]:http://commons.apache.org/proper/commons-cli/
[email]:http://commons.apache.org/proper/commons-email/
[io]:http://commons.apache.org/proper/commons-io/
[lang]:http://commons.apache.org/proper/commons-lang/
[math]:http://commons.apache.org/proper/commons-math/
[net]:http://commons.apache.org/proper/commons-net/
[eps]:http://www.abeel.be/wiki/EPSGraphics
[mail]:https://java.net/projects/javamail/pages/Home





