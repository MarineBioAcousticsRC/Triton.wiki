[**HOME**](Home) > **REMORAS** > [**BLUE WHALE DETECTOR**](Blue-Whale-Detector)

# Blue whale B call detector
## How it works

The blue whale detector detects blue whale B calls by matching spectrograms of the sound recording to a template spectrogram of a blue whale call, called the _kernel_. This template is a down sweep starting, matching the third harmonic of a typical blue whale B call. 

The batch detector divides the sound recordings into blocks of 1 hour, which are then analyzed sequentially. To avoid missing calls that occur on the edges of the blocks, for every next block the last 20 sec of the previous block is added to the recording. Blue whale B calls are typically 10 sec, so this way all calls will be detected. Of course, by adding these 20 seconds there is a possibility of detecting the same call twice: once in the current block and once in the next block. Therefore, all detections that are within 5 seconds of each other will be marked “needs checking”.

## How to use it

### Step 1: Add Blue Whale Detector Remora to Triton

Learn how to download or clone the Triton repository with the Blue Whale Detector Remora repository and how to add the Remora to Triton in [the quick setup section](https://github.com/MarineBioAcousticsRC/Triton/wiki/Quick-Setup).

### Step 2: Batch detector
This function will run a detector on all the files in the folder of your choice. 

* Enter the path to the folder containing the sound recording files in “Input folder”.

* Enter the path to the folder that you would like the output to be in in “Output folder”.

* Set a threshold for detections. Default is 30, but it is important to determine an optimal threshold by first running the detector with various thresholds on a subset of data and determing the percentage of recall and precision. Recall is the percentage of total calls in the subset that was detected by the detector, precision is the percentage of detections that are true detections of calls.

* Specify the frequency settings for the kernel. These settings should be based on measurements from at least 30 manually selected excellent quality B calls that are spaced at least 24 hours apart. The kernel can be based on calls that were detected on another sensor in the same region as the dataset that the detector will be used for. The calls for the kernel should be recorded within six months of the recording that will be analyzed.

* Hit “run detector”.

### Step 3: Output

The output of the detector is two-fold:
1. For every file that was analyzed, a tlab file is created with the times of each detection. This tlab file can be used in GPLreview to evaluate the automatic detections (see wiki GPLreview on Github for further guidance). Note that durations of the detections are all the same, since the detection is based on the starting point of the call.

2. For the entire folder that was analyzed, a csv file is created with the name of the first file in that folder. The csv file gives the time of each detection, the file in which the call was detected, and whether or not the call should be checked for a possible double detection of the same call (column “check”, 0 = no check needed, 1 = check needed).
