[**HOME**](Home) > **REMORAS** > **[[LABELVIS|LabelVis]]**

Welcome to LabelVis!

LabelVis is a piece of MATLAB software developed as a remora for Triton.  It was created to facilitate easy visualization of labelled data from a variety of sources and allows the user to perform any of three main actions: creating labels that are compatible with visualization in Triton (tLabs), loading/visualizing tLab labels overlaid on open plots (LTSA, spectrogram, timeseries), and editing existing labels/saving edited labels. 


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

### 2.2 Create tLabs from detEdit output

From the drop down menu, choose ‘create tLabs from detEdit output’. This allows the user to create tLabs based on any detEdit-compatible file type (ID files, FD (false detection) files, TD (true detection) files, or a full TPWS file). If TPWS is chosen, an additional option to remove false detections from the TPWS file before creating labels becomes available. The full TPWS option will create a .tLab file of all detections stored in TPWS files with the specified file prefix. 

![create_tLabs_detEdit](https://user-images.githubusercontent.com/40473398/86825145-e1b07080-c043-11ea-9af7-24543dc9f236.png)

For all files except ID, the name of the output labels is defined by the user by changing ‘label name’. For ID files, label name is overridden by whatever labels are stored in the ID file (numbers corresponding to the color that the data was brushed in detEdit). Duration of clicks is set to a value generally appropriate for dolphins and should be modified with caution. Click duration value is only used to calculate end times; detEdit files only store the start of each detection of interest while tLab file creation requires both a start and an end time. The time offset is set to a default of 2000 to account for the discrepancy between MATLAB date times and Triton date times, i.e., Triton date times begin with the year 2000. 

Once ‘create tLab File’ is pressed, the status of the label creation will show in the MATLAB console. 

![create_tLabs_detEdit2](https://user-images.githubusercontent.com/40473398/86825141-e117da00-c043-11ea-8a29-8c9ad8cb4a55.png)

Labels will be stored with the specified file prefix (input file prefix)/name (label name) in the specified output directory. 

![create_tLabs_detEdit3](https://user-images.githubusercontent.com/40473398/86825139-e07f4380-c043-11ea-9a51-180e12d7620d.png)


<a name='CT3'/>

# Load/Visualize Labels

This is the main functionality of LabelVis and allows users to plot and consider their current labels against the LTSA as well as the raw data (spectrogram and timeseries plots), primarily to provide greater context for labels and permit fine-scale examination of labelled data. 

<a name='CT3a'/>

### 3.1 Load labels

![load_labels](https://user-images.githubusercontent.com/40473398/86825138-e07f4380-c043-11ea-9a9a-88b8b86aa250.png)

When visualize labels is chosen from the dropdown menu, a window appears that allows up to eight labels to be loaded simultaneously. By pressing each ‘load labels’ button, the user will be able to select the file of labels they want to load. 

![load_labels2](https://user-images.githubusercontent.com/40473398/86825132-df4e1680-c043-11ea-9d8b-996f546a24e5.png)

Selected files will then appear as loaded labels with the check box next to each loaded label set to ‘visible’. 

![load_labels3](https://user-images.githubusercontent.com/40473398/86825123-dcebbc80-c043-11ea-9a95-4bcc3c1c7efc.png)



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
