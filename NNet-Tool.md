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
This tool is designed for acousticians who are not experts in machine learning but wish to use basic deep neural networks as classifiers for signals of interest. These signals must be represented as vectors, such as echolocation click spectra or time series, or as distributions such as inter-click intervals (it is possible to pass in whatever features you want as long as the  vectors have the expected names, more on that below). Multiple features can be concatenated into a longer vector, for example [spectrum, waveform envelope, ICI] and passed into the neural network as one item to be classified. 


<a name='CT2'/>

# How To Use It 
 
<a name='CT2a'/>

Make Train and Test Sets

The easiest way begin with this remora is to work with output from the Cluster Tool remora, which is automatically configured as expected. The Cluster Tool option [save individual cluster files for classifier training](https://github.com/MarineBioAcousticsRC/Triton/wiki/Cluster-Tool#save-individual-cluster-files-for-classifier-training) outputs a directory (e.g. "MyTypes") containing one folder per signal category.

e.g. MyTypes\CuviersBeakedWhale <br />
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;\GervaisBeakedWhale <br />
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;\SpermWhale <br />
&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;&nbsp;\RissosDolphin <br />

<img width="768" alt="Make_train_test" src="https://user-images.githubusercontent.com/4645150/133722049-abdc657a-e263-4960-a308-fb665043eb43.png">


<img width="593" alt="TrainNet" src="https://user-images.githubusercontent.com/4645150/133722227-4eff1b78-6a60-462f-b670-46bccc3b8553.png">

<img width="400" alt="NNet_options" src="https://user-images.githubusercontent.com/4645150/133722327-51917cb3-3360-4b8b-9ed4-119cc3d72606.png">
