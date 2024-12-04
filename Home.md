![Triton Logo](https://user-images.githubusercontent.com/30326591/58835830-d81c3400-860b-11e9-91ed-d81a8e297645.PNG)

# Triton

The Triton Software Package is aimed at evaluating acoustic data that is usually single-channel, long duration, continuous and scheduled duty-cycle time series. The time series data are often transformed to the spectral domain for evaluation as power spectra, spectrograms and Long Term Spectral Averages (LTSA). LTSA plots allow large time-series data sets to be viewed and analyzed, including searching for, noting, and evaluating acoustically significant events, such as dolphin and whale calls or anthropogenic sources. Triton provides the necessary tools to quickly review a large data set via an easy to use graphical user interface (GUI). 

### What is Triton for?

* Read raw HARP data and convert into `XWAV` files. `XWAV` files are similar to WAV files, but also may contain additional header information such as instrument location, depth, name, and most importantly, time and date.  
* Display, modify, and advance through plot frames of time series, spectrogram, and spectra from single and multi-channel `WAV` and `XWAV` files.  
* Create and display LTSAs from a collection of WAV or XWAV files providing long term spectrograms with quick and easy linking to the finer-scale originating WAV or XWAV files by simply clicking on an event of interest in the LTSA plot frame.  
* Save displayed data as `mat` file, `WAV`, `XWAV`, `JPEG`, or other graphical file types.  
* Decimate high sample rate data files and save as lower sample rate XWAVs to allow for easier analysis of low-frequency sounds, for example, baleen whale call analysis from ultrasonic data. 
* Easily add user-developed features with the Remora tool.

### Requirements
The Triton base package requires Matlab's signal processing toolbox. Other toolboxes such as the deep learning toolbox may be required for some Remoras.

## Remoras

Remoras are user-developed MATLAB software routines that can be added into Triton. Remoras provide a means to allow users to customize Triton to fit their own specific needs without modifying Triton's core routines.

### Triton Remoras: 

| **Airgun Detector** | **Explosion Detector** | **Ship Detector** |
| :---: | :---: | :---: |
| ![Airgun_detector_small](https://user-images.githubusercontent.com/29802707/65629865-10fc6200-df89-11e9-9ef6-3ecbcd7361f7.png) | ![Explosions_detector_small](https://user-images.githubusercontent.com/29802707/65629680-a0eddc00-df88-11e9-94e8-2f820eb9b255.png) | ![Ship_detector_small](https://user-images.githubusercontent.com/29802707/65626681-b102bd00-df82-11e9-833c-f0aa02a4fe76.png) |
| [Airgun Detector Guide](Airgun-Detector) | [Explosion Detector Guide](Explosion-Detector) | [Ship Detector Guide](Ship-Detector) | 
| Detects airguns in decimated acoustic data | Detects explosions in decimated acoustic data | Detects ship passages in Long-Term Spectral Averages |

| **Click Detector** | **SPICE Detector** | **Cluster Tool**  |
| :---: | :---: | :---: |
| ![Detector_small](https://user-images.githubusercontent.com/29802707/65629002-78191700-df87-11e9-9693-b49ce83063a8.png) | ![SPICE_Detector_small](https://user-images.githubusercontent.com/29802707/65632819-72273400-df8f-11e9-81fc-e647a5d911f9.png) | ![ClusterTool_small](https://user-images.githubusercontent.com/29802707/65633530-32f9e280-df91-11e9-996c-0345ff55f851.png) |
| [Click Detector Guide](Detector) | [SPICE Detector Guide](SPICE-Detector) | [Cluster Tool Guide](Cluster-Tool) | 
| Detects echolocation clicks in acoustic data using Teager-Kaiser energy | Detects echolocation clicks in acoustic data using a simple received levels energy threshold | Automated unsupervised network-based classification tool for categorizing echolocation click types |

| **LabelVis** | **EchoDet** | **Soundscape Metrics** |
| :---: | :--: | :--: |
| ![LabelVis_small](https://user-images.githubusercontent.com/40473398/86830606-c006b780-c04a-11ea-8a4c-0856fff51e35.PNG) | ![coverPhoto](https://user-images.githubusercontent.com/40473398/150440811-57773933-5f1c-4822-a286-dd926138f74e.PNG) | ![pic3](https://user-images.githubusercontent.com/24683351/75917217-84df4800-5e0e-11ea-8994-f42d887298d0.PNG) |
| [LabelVis Guide](LabelVis) | [EchoDet Guide](EchoDet) | [Soundscape Metrics Guide](Soundscape-Metrics) |
| Create, edit, and visualize labels on Triton LTSA, spectrogram, and timeseries plots. | Detect echosounder pings in acoustic data | Soundscape Metrics - developed for the NOAA National Marine Sanctuaries SanctSound Project  |





