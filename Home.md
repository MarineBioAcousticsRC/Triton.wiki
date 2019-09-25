![Triton Logo](https://user-images.githubusercontent.com/30326591/58835830-d81c3400-860b-11e9-91ed-d81a8e297645.PNG)

# Triton

The Triton Software Package is aimed at evaluating acoustic data that is usually single-channel, long duration, continuous and scheduled duty-cycle time series. The time series data are often transformed to the spectral domain for evaluation as power spectra, spectrograms and Long Term Spectral Averages (LTSA). LTSA plots allow large time-series data sets to be viewed and analyzed, including searching for, noting, and evaluating acoustically significant events, such as dolphin and whale calls or anthropogenic sources. Triton provides the necessary tools to quickly review a large data set via an easy to use graphical user interface (GUI). 

## Remoras

Remoras are user-developed MATLAB software routines that can be added into Triton. Remoras provide a means to allow users to customize Triton to fit their own specific needs without modifying Triton's core routines.

### Triton Remoras: 

^                                              Triton Remoras                                           ^^^
| **Airgun Detector**            | **Explosion Detector**              | **Ship Detector**                |
|--------------------------------|-------------------------------------|----------------------------------|
| ![Airgun_detector_small](https://user-images.githubusercontent.com/29802707/65629865-10fc6200-df89-11e9-9ef6-3ecbcd7361f7.png)| ![Explosions_detector_small](https://user-images.githubusercontent.com/29802707/65629680-a0eddc00-df88-11e9-94e8-2f820eb9b255.png) | ![Ship_detector_small](https://user-images.githubusercontent.com/29802707/65626681-b102bd00-df82-11e9-833c-f0aa02a4fe76.png) |
|     [[Airgun Detector]]        |     [[Explosion Detector]]          |    [[Ship Detector]]             | 
| Tool for detecting airguns in decimated acoustic data | Tool for detecting explosions in decimated acoustic data | Tool for detecting ship passages in Long-Term Spectral Averages|

| **Click Detector**             | **SPICE Detector**                  | **Cluster Tool**                 |
|--------------------------------|-------------------------------------|----------------------------------|
| ![Detector_small](https://user-images.githubusercontent.com/29802707/65629002-78191700-df87-11e9-9693-b49ce83063a8.png) |  |  |
|      [[Click Detector]]        |         [[SPICE Detector]]          |     [[Cluster Tool]]             | 
| Tool for detecting echolocation clicks in acoustic data using Teager-Kaiser energy | Tool for detecting echolocation clicks in acoustic data using a simple received levels energy threshold | Automated unsupervised network-based classification tool for categorizing echolocation click types |




