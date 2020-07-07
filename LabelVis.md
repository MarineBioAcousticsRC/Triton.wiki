[**HOME**](Home) > **REMORAS** > **[[LABELVIS|LabelVis]]**

Welcome to LabelVis!

LabelVis is a piece of MATLAB software developed as a remora for Triton.  It was created to facilitate easy visualization of labelled data from a variety of sources and allows the user to perform any of three main actions...

1.	Create labels that are compatible with visualization in Triton (tLabs)
2.	Load/visualize tLab labels overlaid on open plots (LTSA, spectrogram, timeseries)
3.	Edit existing labels and save edited labels. 


1. <a href="#CT1">**Add Remora to Triton**</a>
1. <a href="#CT2">**Creating tLabs**</a>
   * <a href = "CT2a">**2.1 Create tLabs from a text file**</a>
   * <a href = "CT2b">**2.2 Create tLabs from detEdit output**</a>
1. <a href="#CT3">**Load/Visualize Labels**</a>
   * <a href="#CT3a">**3.1 Load labels**</a>
   * <a href="#CT3b">**3.2 Visualize labels**</a>
1. <a href="#CT4">**Edit and Save Existing Labels**</a>
   * <a href="#CT4a">**4.1 Editing labels on LTSA plot**</a>
   * <a href="#CT4b">**4.2 Editing labels on spectrogram/timeseries plots**</a>


<a name='CT1'/>

# Add Remora to Triton

Learn how to download or clone the Triton repository with the LabelVis Remora in the 
[[quick setup section|Quick-Setup#S1]] and how to 
[[add the Remora to Triton|Quick-Setup#step-4-add-remoras]].

<a name='CT2'/>

# Creating tLabs

The extension .tLab stands for ‘Triton labels’ which are compatible with the Triton software. This portion of LabelVis allows the user to convert labels of various other types into .tLab files.

<a name='CT2a'/>

### 2.1 Create tLabs from a text file

From the LabelVis remora drop down menu, choose ‘create tLabs from Text File’.
 
![create_tLabs_text](https://user-images.githubusercontent.com/40473398/86825153-e2e19d80-c043-11ea-98ce-bdff5f597b9a.png)

A window will open allowing the user to select the desired text file with detection times/labels. These must be stored in one file. 

![create_tLabs_text2](https://user-images.githubusercontent.com/40473398/86825151-e2e19d80-c043-11ea-828b-b5d9e2b2af18.png)

Once the text file has been chosen, a second window will open allowing the user to specify a save location. 

![create_tLabs_text3](https://user-images.githubusercontent.com/40473398/86825148-e2490700-c043-11ea-97b8-d33331ba45a6.png)

Labels will be saved to that location using whatever nomenclature was employed in the original text file to name the labels within. The name of the newly saved file will have the same prefix as the original text file. 

If .cTg files are being used to create output labels, a third window will open asking the user to select the raw file that corresponds to the .cTg file used. This is not necessary when using text files with the .txt extension. 


<a name='CT2b'/>

### Step 2: Cluster Bins

This routine steps through the dataset using short sequential time intervals (usually a few minutes), 
summarizing the features of distinct detections types within those intervals. 

In the _Control_ Window, use the **Remoras** pull-down menu, and select **Cluster Tool > Cluster Bins**.

![init_cluster_bins](https://user-images.githubusercontent.com/)

This will bring up the Cluster Bins interface, in which bin-level clustering preferences 
can be configured. Hover your cursor over the field names to reveal tooltips with
detailed information on the various parameters. 

Preferred settings can be saved or loaded using the **Save/Load Settings** dropdown menu in the 
upper left corner of the interface. Settings can be loaded either from Matlab text files (.m format)
or as Matlab data files (.mat format). Settings saved through the dropdown menu will be stored 
in .mat format.

![cluster_bins_gui](https://user-images.githubusercontent.com/)


#### Output

This routine outputs one Matlab file per input TPWS file containing a binData structure in which
each row represents the signal type(s) found in one time interval as well as other metadata 
associated with that interval. Variables contained in the binData structure include: 

`clickSubset` = Indices of the events in the time interval that were used for clustering.

`clickClusterIds` = Indices of detections assigned to each cluster. This index is relative to `clickSubset`.

`nIsolated` = Indices of events isolated from clusters.

`sumSpec` = Mean spectrum of each cluster identified within the interval.

`nSpec` = Number of events associated with each mean spectrum. 

`percSpec` = Percentage of clustered events assigned to each cluster. Assuming any subset is
randomized, this percentage can be used to estimate the fraction of events in the 
time interval associated with each signal type. 

`nClicks` = Number of events in each interval.

`tInt` = Start and end times of each interval stored as Matlab datenumbers.

`dtt` = Inter-detection interval for each cluster.

`cRate` = Store detection rate distribution.
            
`clusteredTF` = Flag indicating wether or not the data in the interval was clustered (No = 0, Yes = 1). 
Data are not clustered if the number of events in the interval is less than the minimum number of events per cluster.

`clickTimes` = Individual times of events in each cluster.

`envDur` = Distribution of timeseries envelope durations per clusters. 

`envMean` = Mean envelope shape for each cluster.


Additional variables in the output files include:

`p` : Contains the parameters used at runtime.

`TPWSfilename` : Path and filename of associated TPWS file.

`f`: Frequency vector associated with output spectra.


#### Command Line Use

The bin clustering step can also be run in the Matlab command line as

```
ct_cluster_bins(<settings_file_path>)
```

<a name='CT2c'/>

### Step 3: Composite Clusters

This routine operates on the output of Cluster Bins, loading all binned data from the input folder
and clustering on average features and feature distributions to identify the main classes of signals 
in the dataset.

In the _Control_ Window, use the **Remoras** pull-down menu and select **Cluster Tool > Composite Clusters**.

![init_cc](https://user-images.githubusercontent.com/)

This will bring up the Composite Clusters interface, in which cross-bin clustering preferences
can be configured. Hover your cursor over the field names to reveal tooltips with
detailed information on the various parameters. 

Preferred settings can be saved or loaded using the **Save/Load Settings** dropdown menu in the 
upper left corner of the interface. Settings can be loaded either from matlab text files (.m format)
or as matlab data files (.mat format). Settings saved through the dropdown menu will be stored 
in .mat format.

![cc_gui](https://user-images.githubusercontent.com/)

#### Output

Files:

If the "save output" checkbox is checked, this routine will save one `*_types_all.mat` 
file with summary information for all clusters formed, and as well as individual `*_type<N>.mat` 
files containing summary information for each cluster formed.

Individual cluster output files contain the following variables:

`s` = composite clusters settings.

`p` = cluster bins settings (transfered from input files).

`inFileList` = A list of the bin files that were used as input for Composite Clusters.

`TPWSList` = A list of the TPWS files associated with the input bin files (this is included to facilitate 
recovering the individual detections associated with the composite cluster).

`thisType` = A structure containing features and metadata describing the cluster. Fields include: 

`tIntMat` = Time of each bin in cluster.
       
`clickTimes` = Times of all individual detections contributing to the cluster. 
       
`fileNumExpand` = Time of each bin in cluster.
       
`Tfinal{1}` = Mean spectrum of cluster.
	   
`Tfinal{2}` = Mean ICI distribution of cluster.
	   
`Tfinal{3}` = 1st diff mean spectrum.
	   
`Tfinal{4}` = Modal ICI values of all bins in cluster.
	   
`Tfinal{5}` = Mean spectra for each bin in cluster.
	   
`Tfinal{6}` = Index of bin file that each bin came from (relative to inFileList).
	   
`Tfinal{7}` = Time of each bin in cluster.
	   
`Tfinal{8}` = Primary index of bins in this cluster relative to the input set.
	   
`Tfinal{9}` = Subindex of bins in this cluster (useful for cases where multiple 
mean spectra per bin were found.

    
#### Command Line

The bin clustering step can also be run in the Matlab command line as

```
[exitCode,ccOutput] = ct_composite_clusters(<settings_file_path>)
```

where

`exitCode` = 1 (Success) or 0 (Failure) of the routine.

`ccOutput` = A structure with the variables listed above as well as

`outputDataFile` = Name and path of saved data file.
	
`partitions` = A cell array that contains bin indices for each partition iteration, if multiple
iterations were run.


<a name='CT2d'/>

### Step 2: Post-Clustering Options

Various options are possible after composite clusters has run.

#### Save labeled bin times to CSV

Exports a text file with bin times and associated cluster numbers.

#### Save labels for TPWS

Save *_ID1.mat files to go with TPWS files. This is useful for sanity checking the identified
clusters in context. Remember however that only a subset of detections will be labeled because
this is not a complete classification algorithm.

#### Save individual cluster files for classifier training

This tool will create one subfolder per cluster within the output folder and fill each 
with representative examples of the associated cluster. You can rearrange files, merge 
folders, rename folders, or add examples from other clustering iterations and datasets 
to the folders prior to training a classifier using the Classification Remora (in development).

#### Remove types and re-cluster

Allows you to check boxes of clusters that you want to remove from the set, and re-run composite 
clusters without those bins. This is useful for removing noise or highly unique signals
that might negatively affect the distinctions between more similar signal types.
