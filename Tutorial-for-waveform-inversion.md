# Tutorial for waveform inversion

**Note**: This tutorial use the "anselme" branch of the Kibrary project.

## 1. Prerequisite
- Check you have Java 8 installed on your system
- Download the executable JAR file of kibrary (anselme branch) [here](https://www.dropbox.com/s/6mm0cfk259x8l25/kibrary-anselme.jar?dl=1)
- Download [shbpcat](https://github.com/afeborgeaud/shbpcat/archive/master.zip) and [psvbpcat](https://github.com/afeborgeaud/psvbpcat/archive/master.zip) 

## 2. Pre-tests (optional but recommended)

### SHBPCAT
In folder ```shbpcat```:

```bash
make
cd examples
cp -r AK135 AK135_TEST
mpirun -n 3 ../mpi-shbpcat < AK135_SH_5.inf
```
The run should complete in less than 1 minute. You can compare the results with pre-computed files:

```bash
head -n 5 XY01.340A_TA.PB...SH.spc.txt <(java io.github.kensuke1984.kibrary.quick.LookAtBPspc XY01.340A_TA.PB...SH.spc)
```
**Note**: There might be small differences, but they should be within ~10^-8 %

### PSVBPCAT
In folder ```psvbpcat```:

```bash
make
cd examples
cp -r AK135 AK135_TEST
mpirun -n 1 ../mpi-psvbpcat < AK135_PSV.inf
```
The run should complete in less than 2 minute. You can compare the results with pre-computed files:
```bash
head -n 5 XY01.340A_TA.PB...SH.spc.txt <(java io.github.kensuke1984.kibrary.quick.LookAtBPspc XY01.340A_TA.PB...SH.spc)
```
**Note**: There might be small differences, but they should be within ~10^-8 %



## 3. Computation of partial derivatives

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

```bash
cd BPcat
mpirun -n 8 mpi-shbpcat < PREM_SH.inf
```

```bash
cd FPinfo/031704A
mpirun -n 4 mpi-shfp < PREM_SH.inf
```
