[**HOME**](Home) > **REMORAS** > **NeuralNet Tool**

The NeuralNet Remora allows users to generate training and test sets from a set of 
labeled events, save a trained network and classify novel signals with the trained network. 

Warnings: 
- This remora is currently configured to process vector data (e.g. waveforms, spectra, feature distributions), not matrices (e.g. images). 
- This remora requires Matlab's Deep Learning Toolbox. If you do not have this toolbox, consider trying our [standalone Triton implementation](https://github.com/MarineBioAcousticsRC/Triton-Compiled).


1. <a href="#NN1">**How It Works**</a>
1. <a href="#NN2">**How To Use It**</a>

   * <a href="#NN2a">**Step 1: Make Train and Test Sets**</a>
   * <a href="#NN2b">**Step 2: Train Network**</a>
   * <a href="#NN2c">**Step 3: Classify Data**</a>
   * <a href="#NN2d">**Step 4: Post-Classification Options**</a>

<a name='CT1'/>

# How It Works 
This tool is designed for acousticians who are not experts in machine learning but wish to use basic deep neural networks as classifiers for signals of interest. These signals must be represented as vectors. One or more of three possible features are expected: Spectra, waveforms, and inter-click (or inter-detection) distributions. (However, it is possible to pass in whatever features you want as long as the  vectors have the expected names, more on that below). 

It is configured for 2 possible options:
 
* Detection-level learning and classification: In this case, the tool will label individual detections.

* Bin-level learning and classification: In this case, the tool will label averages of multiple detections. The process is similar but additional logic is implemented to keep track of the original detections used in each average.

<a name='CT2'/>

# How To Use It 


The easiest way begin with this remora is to work with output from the Cluster Tool remora, which is automatically configured as expected. The Cluster Tool option [save individual cluster files for classifier training](https://github.com/MarineBioAcousticsRC/Triton/wiki/Cluster-Tool#save-individual-cluster-files-for-classifier-training) outputs a directory (e.g. "MyTypes") containing one folder per signal category.

e.g. MyTypes\CuviersBeakedWhale <br />
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;\GervaisBeakedWhale <br />
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;\SpermWhale <br />
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;\RissosDolphin <br />
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;\Echosounder <br />
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;\Boat <br />


If you have obtained folder structure with output files from the Cluster Tool Remora, you can proceed directly to the first menu item. 

<a name='CT2a'/>

## Make Train and Test Sets

Remora > NeuralNet > Make Train & Test Sets > From Clusters

This window will help you partition your data into balanced, independent training, test and validation sets according to specified percentages. The "bout gap" parameter enforces temporal separation between training and test examples: "Bouts" are defined as independent detection events separated by a minimum number of minutes without detections, and training and test examples cannot be pulled from the same bout. You will need to provide the base directory containing your species/signal specific folders, as well as the filename patterns (wildcards) that need to be matched when searching for detection-level and bin-level files. If you only have one or the other, then you can ignore the wildcards. In general, generation of detection-level sets is much slower than bin-level, because there are many more detections than bins.

Details are given in tooltips if you hover your cursor over the various field names. 

<img width="768" alt="Make_train_test" src="https://user-images.githubusercontent.com/4645150/133722049-abdc657a-e263-4960-a308-fb665043eb43.png">

Detailed input file information:
Detection-level inputs can be created relatively easily: 

<img width="593" alt="TrainNet" src="https://user-images.githubusercontent.com/4645150/133722227-4eff1b78-6a60-462f-b670-46bccc3b8553.png">

<img width="400" alt="NNet_options" src="https://user-images.githubusercontent.com/4645150/133722327-51917cb3-3360-4b8b-9ed4-119cc3d72606.png">
