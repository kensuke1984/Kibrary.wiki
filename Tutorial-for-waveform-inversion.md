# Tutorial for waveform inversion

**Note**: This tutorial use the "anselme" branch of the Kibrary project.

## Prerequisite
- Check you have Java 8 installed on your system
- Download the executable JAR file of kibrary (anselme branch) [here](https://www.dropbox.com/s/6mm0cfk259x8l25/kibrary-anselme.jar?dl=1)

## Computation of partial derivatives

```java
java io.github.kensuke1984.kibrary.Property
```

- pointLocations.inf
- station.inf

Edit the file ```io.github.kensuke1984.kibrary.dsminformation.InformationFileMaker.properties``` as follows

```bash
catalogue True
thetaRange 0.01 110 0.01
```

### pointLocations.inf
Create the file ```pointLocations.inf```. The first line gives the radii (in km) of the voxels. The remaining lines give the latitude and longitude (in degree) of the voxels. The first 5 lines are:

```bash
3505 3555 3605 3655 3705 3755 3805 3855
3.125 -109.375
3.125 -108.125
4.375 -109.375
4.375 -108.125
```

### station.inf

```bash
java io.github.kensuke1984.kibrary.inversion.StationInformationFile .
```

```station.inf``` gives the station code, the network code, the latitude, and longitude. The 5 first lines are:

```
A06 XN 60.6312 -123.4932
GGN CN 45.1184 -66.842
A07 XN 60.9368 -123.0947
ICQ CN 49.5217 -67.2719
A04 XN 59.9811 -122.9164
```

### threedPartial
Run
```bash
java io.github.kensuke1984.kibrary.Operation ifm.properties
```

The ```threedPartial``` folder contains 4 folders with input files for computation of partial derivatives using DSM:
- BPcat: for catalog of backward-propagated wavefield using [shbpcat](https://github.com/afeborgeaud/shbpcat) and [psvbpcat](https://github.com/afeborgeaud/psvbpcat)
- FPinfo: for the forward-propagated wavefield using [shfp]() and [psvfp]()
- FPcat and BPinfo: not used in this tutorial

