The required software is described here: https://gitlab.nikhef.nl/muonlab/muonlab  

# Prerequisites

You should have an installation of the conda or mamba package managers installed. It also helps if you have git installed 
but this is not strictly necessary. 

# Installation

To install the required packages for the muonlab software, install the conda environment (you can also use mamba instead of conda if you have mamba installed). 

```
conda env create -f environment.yml
```

(Note that on conda-forge only PyQt5 is available!)
This will set up a new conda environment that has all necessary packages installed to run the muonlab software. 
Next, you will have to follow the installation instructions of the muonlab software, see here: https://gitlab.nikhef.nl/muonlab/muonlab. 

In essence, you clone the muonlab repository:

```
git clone https://gitlab.nikhef.nl/muonlab/muonlab.git
```

Activate the environment:

```
conda activate muonlab
```

Next, you will have to follow the installation instructions of the muonlab software, see here: https://gitlab.nikhef.nl/muonlab/muonlab. 

In essence, you clone the muonlab repository:

```
git clone https://gitlab.nikhef.nl/muonlab/muonlab.git
```

Then, switch to the directory you cloned the repository to. Then try to run the GUI:

```
python GUI/MuonLab_GUI_PyQt5.py
```

Make sure to use the script with the `_PyQt5` extension, since this is what is installed with conda at the moment. The version of the GUI
without this extension will try to run the GUI with PyQt6. 

# The GUI

First you need to select the correct USB device from the drop down menu at the top. Once the correct USB device is selected, the status should change from "NOT CONNECTED" to "CONNECTED". If this does not happen, disconnect the DAQ box from power and plug it in again and re-try. You may also want to try to dis- and reconnect the USB cable. Make sure to restart the GUI each time. 