![Triton Logo](https://user-images.githubusercontent.com/30326591/58835830-d81c3400-860b-11e9-91ed-d81a8e297645.PNG)

# Triton

The Triton Software Package is aimed at evaluating acoustic data that is usually single-channel, long duration, continuous and scheduled duty-cycle time series. The time series data are often transformed to the spectral domain for evaluation as power spectra, spectrograms and Long Term Spectral Averages (LTSA). LTSA plots allow large time-series data sets to be viewed and analyzed, including searching for, noting, and evaluating acoustically significant events, such as dolphin and whale calls or anthropogenic sources. Triton provides the necessary tools to quickly review a large data set via an easy to use graphical user interface (GUI). 

## Required Software

* Download Triton software on the <> Code tab of Scripps Whale Acoustics / Triton.
* Extract the .zip file into a folder or directory on your computer.
* Start MATLAB and set path to include Triton's folders by using the Set Path option in MATLAB's home tab:

![Set Path](https://user-images.githubusercontent.com/30326591/58836193-f6366400-860c-11e9-9246-99880273a26a.PNG)

## Getting Started

At the MATLAB command prompt >> type in triton to start the program.

Three windows will be displayed:

1. Plot Window (Right) - Displays plots of acoustic time series, spectra, spectrograms and Long Term Spectral Average (LTSA).  

2. Message Window (Lower Left) – Displays information and warnings from users actions such as Plot Window cursor location along with selected data values.  

3. Control Window (Upper Left) – Controls plotting parameters for Plot Window and various file functions.

## Various Features

* Read raw HARP data and convert into XWAV files. XWAV files are similar to WAV files, but also may contain additional header information such as instrument location, depth, name, and most importantly, time and date.  
* Display, modify, and advance through plot frames of time series, spectrogram, and spectra from single and multi- channel WAV and XWAV files.  
* Create and display LTSAs from a collection of WAV or XWAV files providing long term spectrograms with quick and easy linking to the finer-scale originating WAV or XWAV files by simply clicking on an event of interest in the LTSA plot frame.  
* Save displayed data as mat-file, WAV, XWAV, JPEG, or other graphical file types.  
* Decimate high sample rate data files and save as lower sample rate XWAVs to allow for easier analysis of low frequency sounds, for example, baleen whale call analysis from ultrasonic data. 
* Easily add user-developed features with the Remora tool.

## Remoras

Remoras are user-developed MATLAB software routines that can be added in to Triton. Remoras provide a means to allow users to customize Triton to fit their own specific needs without modifying Triton's core routines.

### Triton Remoras: 

[Batch Mode](https://github.com/ScrippsWhaleAcoustics/Triton/wiki/Batch-Mode)

[Interactive Mode](https://github.com/ScrippsWhaleAcoustics/Triton/wiki/Batch-Mode)




