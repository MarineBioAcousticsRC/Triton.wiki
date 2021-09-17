[**HOME**](Home) > **REMORAS** > ** NeuralNet Tool **

The NeuralNet Remora allows users to generate training and test sets from a set of 
labeled events, save a trained network and classify novel signals with the trained network. 

Warnings: 
- This remora is currently configured to process vector data (e.g. waveforms, spectra, feature distributions), not matrices (e.g. images). 
- This remora requires Matlab's Deep Learning Toolbox. If you do not have this toolbox, consider trying our [standalone triton implementation](https://github.com/MarineBioAcousticsRC/Triton-Compiled).


1. <a href="#NN1">**How It Works**</a>
1. <a href="#NN2">**How To Use It**</a>

   * <a href="#NN2a"> **Step 1: Make Train and Test Sets**</a>

         - From clusters
         - From manual labels (in development)

   * <a href="#NN2b">**Step 2: Train Network**</a>
   * <a href="#NN2c">**Step 3: Classify Data**</a>
   * <a href="#NN2d">**Step 4: Post-Classification Options**</a>

<a name='CT1'/>

# How It Works 