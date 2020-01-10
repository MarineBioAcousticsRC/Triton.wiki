[**HOME**](Home) > **REMORAS** > [**SHIP DETECTOR**](Ship-Detector)

The Ship Detector Remora is a repository with user-friendly interfaces to detect ship passages and weather events from Long-Term Spectral Averages (LTSAs). This package was initially developed for this [Ph.D. thesis](https://upcommons.upc.edu/handle/2117/129269) and since then has been expanded for the [Sound Monitoring Project](https://sanctuaries.noaa.gov/science/monitoring/sound/) to support Marine Protected Area management, as well as additional monitoring projects.    

1. <a href="#SH1">**How It Works**</a>
1. <a href="#SH2">**How To Use It**</a>
   * <a href="#SH2a">**Step 1: Add Ship Detector Remora to Triton**</a>
   * <a href="#SH2b">**Step 2: Create LTSA files**</a>
   * <a href="#SH2c">**Step 3: Interactive Detector**</a>
   * <a href="#SH2d">**Step 4: Batch Detector**</a>
   * <a href="#SH2e">**Step 5: Visualize Detections**</a>
   * <a href="#SH2f">**Step 6: Evaluate and Modify Detector Labels**</a>
      * <a href="#Modify">**Modify Detector Labels**</a>
      * <a href="#Eval">**Performance Evaluation of Ship Detector**</a>

<a name='SH1'/>

# How It Works

Events are identified from Long-Term Spectral Averages (LTSA). LTSAs are averaged spectra of a specified time bin and frequency range and aligned over time, resulting in a long-term spectrogram which preserves the temporal-spectral resolution of the acoustic data. The LTSA is analyzed in blocks of data (windows), where the power spectral density estimates (PSD) are averaged in three frequency bands. The three frequency bands are referred to as low-, medium-, and high-frequency bands (see Figure 1). Start and end times of the ship passages and weather events are detected and stored if the three averaged PSD meet multiple conditions:

* **Condition 1**: Amplitude is above a time-dependent amplitude threshold (![thr_line](https://user-images.githubusercontent.com/29802707/65713600-60589600-e04e-11e9-88b1-dc860999b784.png)). The threshold is computed using a histogram method of the averaged PSD, where the histogram is divided into two equal regions, and the mode of each region is taken as the lower and upper levels. The time-dependent threshold is calculated as the mean of the lower- and upper-levels. 

*  **Condition 2**: The event duration above the threshold in the three bands must be longer than a specified time, referred to as Close Passage Duration Threshold. Additionally, the duration in the higher band must be shorter than the medium band, which allows discarding dolphin detections.
Or, the event duration above the threshold in the lower and medium band must be longer than a specified time, referred to as Distant Passage Duration Threshold. Additionally, the duration in the medium band must be shorter than the lower band, which allows discarding sperm whale detections.

* **Condition 3**: Ship passages are distinguished from weather events when averaged received levels of the event in the lower band is above a specified percentage of the background noise in the window.

To ensure that events on the edges of the analysis window are detected, an overlapping sliding window is applied. Sliding time and length of the window can be defined by the user to improve the performance of the detector on different acoustic data sets. 

[![ship_freq_bands](https://user-images.githubusercontent.com/29802707/65712676-69e0fe80-e04c-11e9-9600-601988c43477.png)](https://user-images.githubusercontent.com/29802707/65712676-69e0fe80-e04c-11e9-9600-601988c43477.png)

<a name='SH2'/>

# How To Use It

<a name='SH2a'/>

### Step 1: Add Ship Detector Remora to Triton

Learn how to download or clone the Triton repository with the Ship Detector Remora repository in the [[quick setup section|Quick-Setup#S1]] and how to [[add the Remora to Triton|Quick-Setup#step-4-add-remoras]].

<a name='SH2b'/>

### Step 2: Create LTSA file

In the _Control_ Window, use **Tools** pull-down menu, and select **Make LTSA from Directory of Files**.

![make_ltsa_small](https://user-images.githubusercontent.com/29802707/65742336-90cb1f00-e0a4-11e9-8b76-9392921794bc.png)

First, it will prompt you to select file type: use `1` for WAV files or `2` for XWAV files and specify folder containing audio files. After, it will prompt you to set the LTSA parameters:

* **Time Average**: length of time for each spectral average 
* **Frequency Bin Size** for LTSA (Hz) 

Since these parameters are data sample rate dependent, setup with caution. The default parameters for broad-band HARP data sampled at 200 kHz are usually 5s averages and 200 Hz frequency bins. For lower sample rate such as Soundtrap data (i.e., 48 kHz or 96 kHz), the default parameters are usually 5s averages and 48 Hz frequency bins.

After, select the folder to save the LTSA. It is recommended to choose the same folder as the audio files so that the LTSA can provide a link and index to these fine-scale data files.

:exclamation: The amount of time required to create the LTSA is over several hours, so it is recommended to run overnight, or take time to enjoy a :coffee:.

<a name='SH2c'/>

## Step 3: Interactive Detector

The goal behind the Interactive Detector is to test different settings used by the [[Batch Detector|Ship-Detector#SH2d]] to improve the performance of the detector.

First, load the LTSA file (`.ltsa`) from the _Control_ Window, use **File** pull-down menu, and select **Open LTSA File**.

![open_ltsa](https://user-images.githubusercontent.com/29802707/65791899-7ed69400-e117-11e9-8256-88674b5b41da.png)

Adjust the brightness and contrast of the LTSA plot from the _Control_ Window which are usually set to 40 dB brightness and 100% dB contrast.

After the LTSA file (`.ltsa`) is loaded in the Triton _Plot_ Window, launch the Interactive Detector from the _Control_ Window by using **Remoras** pull-down menu and selecting **Interactive detector (LTSA)**.

![interactive_pulldown](https://user-images.githubusercontent.com/29802707/65792128-f3a9ce00-e117-11e9-9ef5-cb2be34df9aa.png)

It will display the _Ship Detector Motion Control_ Window where settings can be loaded from existing files, modified and/or saved.
 
![motion_control](https://user-images.githubusercontent.com/29802707/65793085-e5f54800-e119-11e9-9df5-d33b97504d56.PNG)

The _Ship Detector Motion Control_ Window contains all the adjustable parameters of the detector. You can load one of the existing settings file from **Load/Save Settings** pull-down menu, and select **Load Detector Settings File**. After, select the **Refresh** button to plot the results of the detector from the current LTSA window.

[![Ship_detector_big](https://user-images.githubusercontent.com/29802707/65900436-dcaeea00-e36a-11e9-8d0a-ab04f868b729.png)](https://user-images.githubusercontent.com/29802707/65900436-dcaeea00-e36a-11e9-8d0a-ab04f868b729.png) 

Based on the detector thresholds being triggered (see [[Detectors' Conditions|Ship-Detector#SH1]]), the results are displayed in different colors and symbols:
* Ship passages are shown in green. 
* Weather events or others are shown blue as ambient.
* Events that triggered the Close Passage Duration Threshold are shown as a circle.
* Events that triggered the Distant Passage Duration Threshold are shown as a cross.

[![ship_window_small](https://user-images.githubusercontent.com/29802707/65914222-e8f47080-e385-11e9-94da-f495f9a7d6b3.png)](https://user-images.githubusercontent.com/29802707/65914469-48eb1700-e386-11e9-94c8-353c6a3d1e88.PNG)
[![ambient_window_small](https://user-images.githubusercontent.com/29802707/65914235-ebef6100-e385-11e9-85d4-651a4896ee37.png)](https://user-images.githubusercontent.com/29802707/65914426-3a9cfb00-e386-11e9-85c3-5c52c9a3f899.PNG)

Once you have found the best parameters for your data, save the settings to a file in the _Ship Detector Motion Control_ Window, use the **Load/Save Settings** pull-down menu, and select **Save Detector Settings File**.

<a name='SH2d'/>

## Step 4: Batch Detector

Run the detector on the entire LTSA file by selecting the **Batch run detector** from the **Ship-Detector** in the **Remoras** pull-down menu. 

![batch](https://user-images.githubusercontent.com/29802707/66008209-3f3adf80-e46a-11e9-8690-9ab520071b7f.png)

It will display the _Ship Detector Batch_ Window where you can load the settings file, verify all the parameters, and modify them if needed before running the detector. A common parameter to modify in this window is the transfer function, which may vary from one recording to another.

![batch](https://user-images.githubusercontent.com/29802707/67038101-a3e57380-f0d3-11e9-8f0f-79526018f7b9.PNG)

Then, click the **Run Detector** button to start the detector. The processing time will vary based on the LTSA parameters, from a couple of minutes to a maximum of 20 minutes.

The detector stores the start and end times of the detections, the corresponding labels, and settings in a `.mat` file in the specified output folder. It also creates a `.tlab` file, which contains the same information but in the format that Triton reads detection labels file. 

<a name='SH2e'/>

## Step 5: Visualize Detections

Visualize the detections in the Triton _Plot_ Window by loading the `.tlab` file from the _Control_ Window, use **Remoras** pull-down menu, and select **Visualize detections** & **Open LTSA File**.

![visualize_pulldown_small](https://user-images.githubusercontent.com/29802707/66008366-def86d80-e46a-11e9-9ecd-375ecedcc4df.png)

It will display the _Visualize labels_ Window, where you can load a maximum of two `.tlab` files if you want to compare results. From the _Visualize labels_ Window, you can control the movement of the LTSA plot forwards or backward, and the display of the detections. Labels from the first file are displayed in white and the second file in red.

![visualize](https://user-images.githubusercontent.com/29802707/66008418-1ff08200-e46b-11e9-9259-6f9355896788.PNG)

If you have other detection files, such as manual detection files that you want to compare with the ship detector results. You can create a `.tlab` file by selecting **Visualize detections** & **Create labels from text file**. 
`.txt` files format accepted:
* Text file from Raven software.
* Text file with three columns: real start time (serial date number), real end time (serial date number), labels. 

### Raven selection table format
Raven selection table is expected to have 13 columns. The first 7 columns are Raven’s default measurements, the next 4 columns are additional Raven measurements, and the last 2 columns are Annotation columns. 
Columns can be labeled anything, for this build, the column header names are:

```
Selection View Channel BeginTimes EndTimes LowFreqHz HighFreqHz BeginDate BeginClockTime EndClockTime DeltaTimes Behavior Notes
```
However, only column 8-10 and 12 are read to create the `.tlab`, which corresponds to the column header names: `BeginDate`, `BeginClockTime`, `EndClockTime`, and `Behavior`.

Begin Date must be of the format `mm/dd/yyyy`. Raven’s default is `yyyy/mm/dd` so make sure you convert to the `mm/dd/yyyy` format. The clock times can be in the format `hh:mm:ss.ssss` or `h:mm:ss.ssss`. An example of this is shown below:

```
Begin Date	Begin Clock Time	End Clock Time
10/04/2019	9:30:00.5123	        10:00:30.1234
```

:warning:: If selection tables were opened with Excel at any point in time you may run into formatting issues. Please make sure that your Begin Date column is of the `mm/dd/yyyy` format and that your times have the decimal seconds (tends to be dropped in Excel). Your selection table must encompass the same time period as your `.ltsa` file. If you have multiple selection tables within the LTSA timespan, you will need to concatenate your Raven selection tables (making sure to only have the header on the first line).

### Three column text file

If you do not have a Raven selection table as input, or would like to bypass the formatting issues, you can simply use a three column text file as input (without headers), with start time (in serial date number), end time (in serial date number), and notes.

Example text in `.txt` file:
```
737301.257199074 737301.262376993 ship  
737301.285584111 737301.286192383 ambient
737301.309148587 737301.312769330 ship
737301.330624409 737301.332742718 ship
```


<a name='SH2f'/>

## Step 6: Evaluate and Modify Detector Labels

1. <a href="#Modify">**Modify Detector Labels**</a>
1. <a href="#Eval">**Performance Evaluation of Ship Detector**</a>

The goal behind the use of the Evaluation Interface is to evaluate and/or modify the output from the [[Batch Detector|Ship-Detector#SH2d]]. The user can evaluate random subsamples of detections, or correct false detections of ship passages using this interface, where snippets of LTSAs for each detection are displayed consecutively for easier evaluation.

Launch the Evaluation Interface from the _Control_ Window by using the **Remoras** pull-down menu, **Ship-detector**, and selecting **Evaluate detections**.

![eval_pulldown](https://user-images.githubusercontent.com/29802707/66008283-83c67b00-e46a-11e9-8942-6e7642dd741b.png)

The following interface will be displayed:

[![Evaluate_start](https://user-images.githubusercontent.com/29802707/72180589-5445d980-339c-11ea-9797-0717d8ba881c.PNG)](https://user-images.githubusercontent.com/29802707/72180589-5445d980-339c-11ea-9797-0717d8ba881c.PNG)

Load the detection `.mat` file by selecting the detection folder in the interface, ![D_L_small](https://user-images.githubusercontent.com/29802707/66008250-6a253380-e46a-11e9-8ecf-a5086ede3916.png), followed by the corresponding `.ltsa` file by selecting the ltsa folder.

Press the green _Plot_ button to start to visualize the detections:

[![Evaluate_plotted](https://user-images.githubusercontent.com/29802707/72180588-5445d980-339c-11ea-84b6-23789e0fc5a8.PNG)](https://user-images.githubusercontent.com/29802707/72180588-5445d980-339c-11ea-84b6-23789e0fc5a8.PNG)

Detections labeled as ship passages are displayed with a green line on top of the plot, and red if labeled as ambient.

The size of the window, frequency ranges and brightness can be adjusted. Also, you can use _Start Detection_ to jump to the desired detection.
 
<a name='Modify'/>

### Modify Detector Labels

Any modification done with the Evaluation Interface will update the corresponding `.mat` file and `.tlab` file. If the user had specified in the settings file to store detections to a '.csv' file, this file will be updated as well.  

The modification process can be done by annotating the entire window once or by selecting detections using the buttons in the _Modify Label Detections_ section in the interface, as follows: 

[![modify_labels](https://user-images.githubusercontent.com/29802707/66008140-0995f680-e46a-11e9-91ff-ac0acd0b3173.gif)](https://user-images.githubusercontent.com/29802707/66008140-0995f680-e46a-11e9-91ff-ac0acd0b3173.gif)

<a name='Eval'/>

### Performance Evaluation of Ship Detector

Evaluate a subsample of detections by selecting the _Evaluate Random Subsamples_ button in the interface, and specify the number of subsamples you want to evaluate, as follows:
[![evaluate_detections](https://user-images.githubusercontent.com/29802707/72180594-57d96080-339c-11ea-8e1b-d66b85a68f30.gif)](https://user-images.githubusercontent.com/29802707/72180594-57d96080-339c-11ea-8e1b-d66b85a68f30.gif)

In this example, the user evaluates 20 subsamples from a total of 121 detections. Use the _Modify Label Detections_ section in the interface to modify the false detection to the correct label. All modifications are evaluated and stored in a '.csv' file to compute the performance metrics of the detector. The performance metrics are true positives, false positives, true negatives, false negatives, precision, and recall.

The '.csv' file is stored in the same folder as the loaded '.mat' detection file and it is named according to the number of subsamples selected. In this case, the '.csv' file is named 'Eval_20_Ship_detections_GofMX_GC05_disk09_5s_100Hz.csv'.
 
Example text in `.csv` file:
```
ISOStartTime	ISOEndTime	StartTime	EndTime	DetectorLabels	Detector	UserEval	TP	FP	FN	TN	Precision	Recall	Comments
2012-07-22T07:33:40.000Z	2012-07-22T08:19:05.000Z	41112.31505	41112.34659	ambient	0	0	0	0	0	1	0.857142857	1	Caveat! False Negative does not include the missed detections by the thresholds of the detector. Mannually review the missed detections using the Visualize Detections interface and add them to the total number of False Negative
2012-07-23T08:58:05.000Z	2012-07-23T09:22:25.000Z	41113.37367	41113.39057	ship	1	1	1	0	0	0	NaN	NaN	
2012-07-24T00:43:05.000Z	2012-07-24T01:22:45.000Z	41114.02992	41114.05747	ship	1	1	1	0	0	0	NaN	NaN	
2012-07-24T08:24:25.000Z	2012-07-24T09:46:10.000Z	41114.35029	41114.40706	ambient	0	0	0	0	0	1	NaN	NaN	
2012-07-27T09:24:15.000Z	2012-07-27T10:05:15.000Z	41117.39184	41117.42031	ship	1	1	1	0	0	0	NaN	NaN	
2012-07-27T18:33:50.000Z	2012-07-27T19:01:30.000Z	41117.7735	41117.79271	ambient	0	0	0	0	0	1	NaN	NaN	
2012-07-28T12:47:00.000Z	2012-07-28T13:19:35.000Z	41118.53264	41118.55527	ship	1	1	1	0	0	0	NaN	NaN	
2012-07-28T18:47:20.000Z	2012-07-28T19:10:15.000Z	41118.78287	41118.79878	ship	1	1	1	0	0	0	NaN	NaN	
2012-07-30T13:06:10.000Z	2012-07-30T13:39:50.000Z	41120.54595	41120.56933	ship	1	0	0	1	0	0	NaN	NaN	
2012-08-01T22:02:20.000Z	2012-08-01T22:35:50.000Z	41122.91829	41122.94155	ship	1	1	1	0	0	0	NaN	NaN	
2012-08-02T12:58:25.000Z	2012-08-02T13:27:00.000Z	41123.54057	41123.56042	ship	1	1	1	0	0	0	NaN	NaN	
2012-08-02T19:43:10.000Z	2012-08-02T20:25:30.000Z	41123.82164	41123.85104	ship	1	1	1	0	0	0	NaN	NaN	
2012-08-02T23:31:10.000Z	2012-08-03T00:44:10.000Z	41123.97998	41124.03067	ship	1	1	1	0	0	0	NaN	NaN	
2012-08-03T05:57:15.000Z	2012-08-03T06:37:25.000Z	41124.24809	41124.27598	ambient	0	0	0	0	0	1	NaN	NaN	
2012-08-03T20:58:35.000Z	2012-08-03T22:45:15.000Z	41124.87402	41124.94809	ship	1	1	1	0	0	0	NaN	NaN	
2012-08-05T13:54:15.000Z	2012-08-05T14:17:15.000Z	41126.57934	41126.59531	ship	1	1	1	0	0	0	NaN	NaN	
2012-08-05T16:44:20.000Z	2012-08-05T18:19:05.000Z	41126.69745	41126.76325	ambient	0	0	0	0	0	1	NaN	NaN	
2012-08-07T04:50:35.000Z	2012-08-07T05:21:30.000Z	41128.20179	41128.22326	ship	1	1	1	0	0	0	NaN	NaN	
2012-08-08T02:16:20.000Z	2012-08-08T02:50:15.000Z	41129.09468	41129.11823	ship	1	0	0	1	0	0	NaN	NaN	
2012-08-08T13:27:30.000Z	2012-08-08T14:34:40.000Z	41129.56076	41129.60741	ambient	0	0	0	0	0	1	NaN	NaN	

```

<details>

_<summary>Click here to see example text in '.csv' file</summary>_

```Excel
ISOStartTime	ISOEndTime	StartTime	EndTime	DetectorLabels	Detector	UserEval	TP	FP	FN	TN	Precision	Recall	Comments
2012-07-22T07:33:40.000Z	2012-07-22T08:19:05.000Z	41112.31505	41112.34659	ambient	0	0	0	0	0	1	0.857142857	1	Caveat! False Negative does not include the missed detections by the thresholds of the detector. Mannually review the missed detections using the Visualize Detections interface and add them to the total number of False Negative
2012-07-23T08:58:05.000Z	2012-07-23T09:22:25.000Z	41113.37367	41113.39057	ship	1	1	1	0	0	0	NaN	NaN	
2012-07-24T00:43:05.000Z	2012-07-24T01:22:45.000Z	41114.02992	41114.05747	ship	1	1	1	0	0	0	NaN	NaN	
2012-07-24T08:24:25.000Z	2012-07-24T09:46:10.000Z	41114.35029	41114.40706	ambient	0	0	0	0	0	1	NaN	NaN	
2012-07-27T09:24:15.000Z	2012-07-27T10:05:15.000Z	41117.39184	41117.42031	ship	1	1	1	0	0	0	NaN	NaN	
2012-07-27T18:33:50.000Z	2012-07-27T19:01:30.000Z	41117.7735	41117.79271	ambient	0	0	0	0	0	1	NaN	NaN	
2012-07-28T12:47:00.000Z	2012-07-28T13:19:35.000Z	41118.53264	41118.55527	ship	1	1	1	0	0	0	NaN	NaN	
2012-07-28T18:47:20.000Z	2012-07-28T19:10:15.000Z	41118.78287	41118.79878	ship	1	1	1	0	0	0	NaN	NaN	
2012-07-30T13:06:10.000Z	2012-07-30T13:39:50.000Z	41120.54595	41120.56933	ship	1	0	0	1	0	0	NaN	NaN	
2012-08-01T22:02:20.000Z	2012-08-01T22:35:50.000Z	41122.91829	41122.94155	ship	1	1	1	0	0	0	NaN	NaN	
2012-08-02T12:58:25.000Z	2012-08-02T13:27:00.000Z	41123.54057	41123.56042	ship	1	1	1	0	0	0	NaN	NaN	
2012-08-02T19:43:10.000Z	2012-08-02T20:25:30.000Z	41123.82164	41123.85104	ship	1	1	1	0	0	0	NaN	NaN	
2012-08-02T23:31:10.000Z	2012-08-03T00:44:10.000Z	41123.97998	41124.03067	ship	1	1	1	0	0	0	NaN	NaN	
2012-08-03T05:57:15.000Z	2012-08-03T06:37:25.000Z	41124.24809	41124.27598	ambient	0	0	0	0	0	1	NaN	NaN	
2012-08-03T20:58:35.000Z	2012-08-03T22:45:15.000Z	41124.87402	41124.94809	ship	1	1	1	0	0	0	NaN	NaN	
2012-08-05T13:54:15.000Z	2012-08-05T14:17:15.000Z	41126.57934	41126.59531	ship	1	1	1	0	0	0	NaN	NaN	
2012-08-05T16:44:20.000Z	2012-08-05T18:19:05.000Z	41126.69745	41126.76325	ambient	0	0	0	0	0	1	NaN	NaN	
2012-08-07T04:50:35.000Z	2012-08-07T05:21:30.000Z	41128.20179	41128.22326	ship	1	1	1	0	0	0	NaN	NaN	
2012-08-08T02:16:20.000Z	2012-08-08T02:50:15.000Z	41129.09468	41129.11823	ship	1	0	0	1	0	0	NaN	NaN	
2012-08-08T13:27:30.000Z	2012-08-08T14:34:40.000Z	41129.56076	41129.60741	ambient	0	0	0	0	0	1	NaN	NaN	
```

</details>