[**HOME**](Home) > **REMORAS** > [**SOUNDSCAPE METRICS**](Soundscape-Metrics)

Soundscape Metrics - developed for the NOAA National Marine Sanctuaries SanctSound Project  

This Triton Remora calculates long-term spectral averages (LTSAs) from audio recordings with user defined time and frequency resolution. These LTSAs can then be read to compute soundscape metrics such as power spectral density, third-octave levels, octave levels and broadband levels over longer, user-specified time bins.

1. <a href="#SH1">**Installation**</a>
1. <a href="#SH2">**Remora: Soundscape Metrics**</a>
   * <a href="#SH2a">**Step 1: Make Soundscape LTSAs**</a>
     * <a href="#SH2a1">**General Settings**</a>
     * <a href="#SH2a2">**LTSA Parameter Settings**</a>
     * <a href="#SH2a3">**Save/Load Settings**</a>
     * <a href="#SH2a4">**Difference to "standard" LTSA**</a>
   * <a href="#SH2b">**Step 2: Compute Soundscape Metrics**</a>
     * <a href="#SH2b1">**General Settings**</a>
     * <a href="#SH2b2">**Data Analysis Parameter Settings**</a>
     * <a href="#SH2b3">**Data Calibration Settings**</a>
     * <a href="#SH2b4">**Save/Load Settings**</a>

<a name='SH1'/>

# Installation

![pic1](https://user-images.githubusercontent.com/24683351/75913040-0b902700-5e07-11ea-93c7-87a5489c584e.PNG)

* Start Triton
* Select Remoras/ Add Remora - choose Soundscape Metrics to install
* Triton needs to be restarted

<a name='SH2'/>

# REMORA: Soundscape Metrics

![pic2](https://user-images.githubusercontent.com/24683351/75914409-8c502280-5e09-11ea-9048-bf569c11770b.PNG)

The pulldown menu for REMORA Soundscape Metrics has 4 options: 
* Options 1 and 2 are functioning for the purpose of the SanctSound Project with use of SoundTrap data; descriptions and caveats below
* CAUTION: 
   * Option “Load Soundscape LTSA” is for viewing purposes and only partially working
   * Option “Plot Soundscape Metrics” has not been implemented yet

<a name='SH2a'/>

### Step 1: Make Soundscape LTSAs

<a name='SH2a1'/>

#### General Settings

* Define input and output directory, output filename by either selecting through the user interface or by typing into the text box

<a name='SH2a2'/>

#### LTSA Parameter Settings

* Define “Averaging Time” in seconds (default is 1 s)
* Define “Frequency Bin Size” in Hertz (default is 1 Hz)
* Define “Length of LTSA” in days (default is 7 days); using default settings and 48 kHz sampling rate, file size per LTSA is ~57 GB; IMPROVEMENT: (maybe) all at once instead of increments
* Define “Start with LTSA #”, in case one needed to resume computation mid deployment 
(default 1)
* Define “File Type” (default 1 = WAV); CAUTION: file type 2 = XWAV – not yet tested
* Define “Data Type” (default 5 = SoundTrap); CAUTION: file type 1 = HARP – not yet tested
* Define “Data Channel Number” (default 1); CAUTION: other channels not yet tested

<a name='SH2a3'/>

#### Save/Load Settings

* Optional  "Save/Load Settings"; advisable to save settings for future documentation

![pic3](https://user-images.githubusercontent.com/24683351/75917217-84df4800-5e0e-11ea-8994-f42d887298d0.PNG)

<a name='SH2a4'/>

#### Difference to "standard" LTSA

* 32 versus 64 bit depth for byte location directory; smaller bit depth in “standard” LTSA when using higher compression factors (e.g. 5s / 100 Hz resolution for 100 kHz Nyquist data).
* Integer versus floating point (single) values for spectral values.

<a name='SH2b'/>

### Step 2: Compute Soundscape Metrics

<a name='SH2b1'/>

#### General Settings

* Define input and output directory by either selecting through the user interface or by typing into the text box 
* Define which input LTSA file number to start with in case only a subset of interest IMPROVEMENT: expand this to first/last file or (maybe) start/stop time
* Select output file type; CSV or LTSA; multiple selections possible; 
CAUTION: output as LTSA not yet implemented – should be expanded to two output options – “standard” LTSA for e.g. ship detector use; “Soundscape Metrics” LTSA for further metrics computation

<a name='SH2b2'/>

#### Data Analysis Parameter Settings

* Define band edges of output product in Hertz, will crop spectra to desired low and high frequency band (default low: 20 Hz; default high: 24000 Hz)
* Define averaging resolution in time and frequency (default 1 h, i.e. 3600 seconds; 1 Hz)
* Define what percentage of coverage the average needs to have (e.g. default 3600 seconds average; 50% coverage means that at least 1800 seconds need to be available for the average to be computed); 
IMPROVEMENT: check which portion of the average is available and whether that is representative of the time period
* Select all analysis types to be computed; (default all selected: Broadband Level, Octave Level, Third Octave Level, Power Spectral Density)
* Select averaging type to be computed; (default: median) – calculation based on arithmetic computation for mean, median and percentiles within the averaging time period / frequency bin
IMPROVEMENT: add logarithmic mean calculation as a user option
* Select removal of erroneous data; CAUTION: removal not yet implemented
<a name='SH2b3'/>

#### Data Calibration Settings

* Select “Calibrate Data” if absolute received levels are desired
* Choose between “Single Value” and “Transfer Function” calibration; IMPROVEMENT: no default selection of radio button
* If “Single Value”: input full system sensitivity in decibels
* CAUTION: not yet implemented - If “Transfer Function”: choose transfer function either through the “Select TF” button and user interface or by typing the full path and file name into the text box

<a name='SH2b4'/>

#### Save/Load Settings

* Optional “Save/Load Settings”; advisable to save settings for future documentation; 
however, log file is also written when computation starts

![pic4](https://user-images.githubusercontent.com/24683351/75918580-dab4ef80-5e10-11ea-84c9-cd975cb5bcdc.PNG)













