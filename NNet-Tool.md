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

Add Noise: The tool can add noise to training examples to try to boost variability when sample sizes are small, however this may affect classification accuracy on novel data later on, therefore, this option should be used with caution.

Details are given in tooltips if you hover your cursor over the various field names. 

<img width="400" alt="Make_train_test" src="https://user-images.githubusercontent.com/4645150/133722049-abdc657a-e263-4960-a308-fb665043eb43.png">

Detailed input file information:
Detection-level inputs can be created relatively easily: 


<a href="#NN2b">

**Step 2: Train Network**</a>
The output of step 1 will create 3 files, one each for training, testing and validation. The tool will try to pre-populate the file names from the previous step in this window, unless you have closed the session since running step 1.

<img width="400" alt="TrainNet" src="https://user-images.githubusercontent.com/4645150/133722227-4eff1b78-6a60-462f-b670-46bccc3b8553.png">

The network designs created with this tool are very simple, but generally effective. The network will consist of 1 input layer, and 1 output layer, with N fully-connected hidden layers in between. All hidden layers are the same width. We recommend using 4 hidden layers in Matlab versions 2019 and prior, because in our experience >4 layers will fail to learn. In recent Matlab versions (2020+) more hidden layers are effective due to changes in how networks are initialized, and deeper networks may succeed. It is standard practice to use layer sizes which are a power of 2 (e.g. 128, 256, 512...) however in practice we have not noticed efficiency differences between powers of 2 and nearby round numbers (e.g. 250 vs. 256). 

When choosing your parameters, consider the following:
* Wider and deeper networks store more information, however they may also be prone to overtraining.
* Larger networks are more computationally intensive to train.
* You will probably want to adjust your hidden layer width to be similar or slightly larger than your input vector size.
* Dropout is a parameter that controls overtraining and improves the ability of your model to generalize to new data. 50% is standard.
* If you have 1000 training examples, a batch size of 10, and run 20 epochs then the neural network will iterate through 100 (1000/100) steps in each epoch, and will run until it stops learning, or completes 20 epochs. In each epoch, all training examples are fed in, but the order is shuffled. A common batch size is the square root of your training set size, but this is a highly-debated parameter.
* If the network performance on the validation set starts to deteriorate (a sign of overtraining), the network will quit training before completing all epochs.
* There are many other tunable parameters in deep nets and alternative configurations which are not adjustable through the gui, but can be modified in the underlying scripts if you are Matlab savvy.

***Step 2 Outputs:
Files:
1) A .txt diary file will be created, this file can be opened with any text editor, and will give you valuable information on the technical details of your network design and parameterization, details on how the network learned with each iteration/epoch, and final overall accuracy and confusion when evaluated on the test set.
2) 
Plots:
1) **\^*TrainingProgress.png** This is an image of the final state of the training gui, a Matlab builtin tool which will appear and update in real time during network training

<img width="400" alt="NNet_training" src="https://user-images.githubusercontent.com/4645150/133844580-5e766cd0-d5fc-463e-9539-2da4e3add1c0.png">

2) **\*ConfusionTrain.png & \*ConfusionTest.png** These confusion matrices can help you understand where your network is working well or failing to distinguish things. Training confusion should not be reported as a final result, but can be useful for troubleshooting. Test (a.k.a. evaluation) confusion is more important, because it applies to data that the network did not see during training. Be aware that performance on subsequent datasets (e.g. if you apply this network to an entire new dataset) may differ substantially.

<img width="200" alt="NNet_training" src="https://user-images.githubusercontent.com/4645150/133845378-509ba64a-dee7-40a9-86e9-da06071b78f8.png">

3) 

<img width="200" alt="NNet_options" src="https://user-images.githubusercontent.com/4645150/133722327-51917cb3-3360-4b8b-9ed4-119cc3d72606.png">
