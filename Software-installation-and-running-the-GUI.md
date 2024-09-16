# Prerequisites

_Note: if you are using an SDU laptop from our lab, all the required software should already by installed. You can then skip this part and continue reading in the section "The GUI"_

You should have an installation of the conda or mamba package managers installed. It also helps if you have git installed 
but this is not strictly necessary. 

# Installation

To install the required packages for the muonlab software, install the conda environment (you can also use mamba instead of conda if you have mamba installed). 

```bash
conda env create -f environment.yml
```

(Note that on conda-forge only PyQt5 is available!)
This will set up a new conda environment that has all necessary packages installed to run the muonlab software. 

Now activate the environment and install PyQt6 via `pip`:

```bash
conda activate muonlab
pip install PyQt6
```

Next, you will have to follow the installation instructions of the muonlab software, see here: https://gitlab.nikhef.nl/muonlab/muonlab. 

In essence, you clone the muonlab repository:

```bash
git clone https://gitlab.nikhef.nl/muonlab/muonlab.git
```

Then, switch to the directory you cloned the repository to and run the GUI. 

# The GUI

Connect the DAQ box via USB to your computer. In the cloned directory, run the GUI:

```bash
python GUI/MuonLab_GUI.py --pmt R580
```

You can also use the script with the `_PyQt5` extension, but since you installed `PyQt6` via `pip` above, both should work and the script without the extension is the preferred one. The flag `--pmt R580` specifies the photomultiplier we are using. You are prompted a safety question, and you can just type `Y` and enter to launch the GUI. 

First you need to select the correct USB device from the drop down menu at the top. If you forgot to connect the USB cable, close the GUI, connect the cable and restart the GUI. Once the correct USB device is selected, the status should change from "NOT CONNECTED" to "CONNECTED". If that's not the case, you might get an error warning that you need to change permissions for the mounted USB device. If that's the case, follow the instructions, i.e., close the GUI and type into the terminal

```bash
sudo chmod 777 /dev/ttyUSB0
```

but replace the `/dev` with the one prompted / selected from the drop down menu. If that's not working or you're not running a UNIX system, try disconnecting the DAQ box from power and plug it in again and re-try. You may also want to try to dis- and reconnect the USB cable. Make sure to restart the GUI each time. 