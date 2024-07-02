# Welcome to the CryoCARE wiki!

CryoCARE is a program for denoising tomograms using machine learning. It was developed by Tim-Oliver BUCHHOLZ and Florian JUG, and is available on the following GitHub: https://github.com/juglab/cryoCARE_pip. It trains a denoising U-Net for tomographic reconstruction using the Noise2Noise training paradigm. The user is asked to provide two tomograms of the same sample, one even and one odd. These even and odd tomograms correspond to the different inclinations of the tilt-series during image acquisition. For example, even tomograms correspond to images at 2, 4, 6° and odd tomograms to images at 1, 3, 5°. CryoCARE will then compare these two tomograms to train the program to know what is noise and what is not.

CryoCARE uses JSON (JavaScript Object Notation) configuration files and runs in three steps after installation, all of which are explained below. These three steps can be carried out either on the command line (for this, please read the following README: hhttps://github.com/juglab/cryoCARE_pip?tab=readme-ov-file#readme ) or via the Graphical User Interface (GUI) I've developed, part that I will develop further here.


## 1. Installing CryoCARE
To install CryoCARE on CUDA11, Miniconda (https://docs.anaconda.com/miniconda/miniconda-install/) must first be installed, to enable the creation of the specific Conda environment. Once Miniconda has been installed, follow the installation instructions below in your terminal.
`conda create -n cryocare_11 python=3.8 cudatoolkit=11.0 cudnn=8.0 -c conda-forge`
`conda activate cryocare_11`
`pip install tensorflow==2.4`
`pip install cryoCARE`

For CUDA10, Miniconda must also be installed, but the installation pipeline is slightly different, so you need to follow these commands in your terminal. 
`conda create -n cryocare -c conda-forge -c anaconda python=3 keras-gpu=2.3.1`
`conda activate cryocare`
`pip install cryoCARE`


## 2. Launch the CryoCARE GUI
There are 2 ways to launch the CryoCARE GUI. The first is to manually activate the Conda cryocare_11 environment, then launch the pipeline with the command
`python .\CryoCARE_pipeline.py`

The second is to simply launch the Bash file start_pipeline_CryoCARE.sh with the command
`bash start_pipeline_CryoCARE.sh`
	
The main advantage of the second option is that it automatically activates the correct Conda environment and deactivates it as soon as the GUI is closed.


## 3. Prepare Training Data with CryoCARE GUI
When you arrive at the GUI, you will be presented with 3 tabs, as CryoCARE takes place in 3 steps. The first tab is Prepare Training Data to prepare data for the training because CryoCARE is a machine learning program. 

The first 2 buttons (Import Odd Files for Training and Import Even Files for Training) allow you to select your odd and even tomograms in your file explorer. You can select several tomograms of each kind and a list will appear at the bottom of the GUI. However, it's important to note that the order in the even and odd lists must be identical, otherwise the training won't work.

Also, it’s important to note that if training is carried out on several very different tomograms, the prediction is very average, even if the tomogram to be predicted is among those used for training. On the other hand, when training is carried out on a visually similar tomogram, with the same features and noise as the one to be predicted, the prediction obtained is correct. Finally, if training is carried out on the tomogram to be predicted, the prediction is good.

Preparation of training data is done by creating a JSON file, which will be generated automatically when you click on Generate train_data_config.json. This file will be saved and you can change its name as you wish. What's more, you can view it using the command 
`nano train_data_congfig.json`

After generating the JSON file, all you need to do is click on the Prepare Training Data button. The command will run automatically, you should see a progress bar, and when finished, the text "Training data prepared successfully.” will be displayed. This stage is very quick, taking just a few seconds.


## 4. Training Data with CryoCARE GUI
To execute the second step, you need to switch to the Run Training tab. On this tab, only two buttons will be available. The first (Generate training_data.json) allows you to generate and save a 2nd JSON file (here too, you can change the name of your file if required). The second button (Run Training) is used to run the training. The command will run automatically, you should see a progress bar, and when finished, the text "Training completed successfully. ” will be displayed. However, this step is long, even very long, and can take anywhere from tens of minutes to several hours, depending on the number of tomograms you supply.


## 5. Prediction with CryoCARE GUI
The final step is to predict the denoising of the tomograms. Go to the Run Prediction tab and once again generate a JSON file using the Generate predict_config.json button, after selecting the odd and even tomograms to be denoised using the first 2 buttons. The "n_tiles" parameter in predict_config.json, corresponding to the initial number of tiles per dimension, may need to be modified. For example, on some IBS machines, the n_tiles parameter had to be changed from [1,1,1] to [4,4,4], otherwise program execution would be aborted. To modify it, use the command
`nano predict_config.json`

To view your denoised tomograms, you must go either through the file explorer or via the command line in the automatically generated predictions folder within the CryoCARE folder. Be careful, however, if a predictions folder already exists in this location due to an old run of CryoCARE, the step will be aborted and your tomograms will not be denoised. You must therefore remember to recover all your tomograms and delete the predictions folder after each use.
