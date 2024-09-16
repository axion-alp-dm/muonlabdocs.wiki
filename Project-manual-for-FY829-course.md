This page provides a manual for the experimental setup and implementation for the MuonLab measurements for the course _FY829: Research activities in experimental physics_ for first semester master students at SDU. Please refer also to the [_itslearning_](sdu.itslearning.com) page for additional information on the course. 

The page is intended to give you guidance on the theoretical background you should read up on **_before and during_** the project. It also describes the basic setup of the MuonLab detectors, as well as the checks and final measurements, you will perform. Throughout this page, you will find some questionnaires that you should be able to answer at some point during the project. They provide you some guidance on the level of theoretical background knowledge we expect you to have, what things to check when you set up the measurement, and the data analysis you should perform in the end. 

This manual should not be regarded as set in stone. Things are likely to change with time and you should always discuss the progress of your project with your teacher. 

Enjoy!

# Literature

Below is a list of book chapters that you can read in order to prepare for the project. All books are accessible as full online text through the [SDU library](https://www.sdu.dk/en/bibliotek).

1. _Claus Grupen, Astroparticle physics_, Ch. 6.1, 7.1, 7.2 provide a general overview over cosmic rays, interaction of charged particles with matter can be found in Ch. 4.1, 4.2 [SDU library link](https://link-springer-com.proxy1-bib.sdu.dk/book/10.1007/978-3-030-27339-2)
2. _Bogdan Povh et al., Particles and Nuclei_, Ch. 10.1-10.3, 10.5 provide a review of the weak interaction [SDU library link](https://link-springer-com.proxy1-bib.sdu.dk/book/10.1007/978-3-662-46321-5)
3. _Wolfgang Demtröder, Nuclear and Particle Physics_,  Ch. 3.2.1 for nuclear decay low, Extra: 4.2.1 (derivation of ionization loss, classically), basic idea of a scintillator: 4.3.2, more information on leptons: 7.1, 7.3 [SDU library link](https://link-springer-com.proxy1-bib.sdu.dk/book/10.1007/978-3-030-58313-2) 
4. _William Leo: Techniques for Nuclear and Particle Physics experiments_, Ch. 7.1, 7.2.3, 7.6 provide a good overview of (plastic scintillators), Ch. 8.1 -8.4, 8.5.4, 8.6, 8.7 give in-depth information on photo-multiplier tubes. Ch. 2.2.1-2.2.7, 2.6 give additional information on energy losses when charged particles traverse matter [SDU library link](https://link-springer-com.proxy1-bib.sdu.dk/book/10.1007/978-3-642-57920-2)
5. Particle Data Group: review on interactions of particles with matter [PDG review, Ch. 34](https://pdg.lbl.gov/2024/reviews/rpp2024-rev-passage-particles-matter.pdf)
6. [Guan et al. (2015)](https://arxiv.org/abs/1509.06176): Analytical description of muon spectrum


# Questions on cosmic rays and cosmic muons

Especially with references 1. and 2. above you should be able to answer the following questions. These will be discussed _before_ we setup the measurement. 

- [x] What's the most abundant particle species found for primary cosmic rays?
- [x] What's the composition of primary cosmic rays and why are light elements more abundant than the average abundance found in the solar system? 
- [x] What is the general shape of the primary cosmic ray spectrum?
- [x] What is the origin of the "knee" feature in the spectrum?
- [x] Why are there cut offs at low and high energies in the spectrum?
- [x] What are possible sources of primary cosmic rays up to the knee and at energies beyond the knee?
- [x] What are the main processes that create secondary cosmic rays at sea level?
- [x] What is the composition of the secondary cosmic rays at sea level?
- [x] What are the conserved quantities in interactions of leptons?
- [x] What type of interactions do leptons participate in?
- [x] Naively, one expect the charged pion to decay through $\pi^\pm \to e^\pm + \overset{(-)}{\nu}_e$, i.e., a decay to an electron (positron) and an electron (anti-) neutrino. However, this process is strongly suppressed compared to the decay to a muon and a muon (anti-) neutrino, $\pi^\pm \to \mu^\pm + \overset{(-)}{\nu}$. Why is this the case?
- [x] How could we ensure that only muons reach our detector and not other charged secondary cosmic rays?
- [x] How do you explain that we mainly observe positively charged muons at sea level?
- [x] How does the muon spectrum depend on the zenith angle?
- [x] What is the shape of the muon momentum spectrum at sea level?
- [x] At what momentum is this spectrum maximized?
- [x] What's the live time and the travel distance of the majority of muons?
- [x] Calculate the momentum of muons created through the decay of charged pions and kaons at rest

# Setting up measurements 

After the the initial discussion of the theory background, we will proceed in setting up the measurements, as it takes at least a week to collect sufficient amounts of data for the later analysis. 

## Familiarize yourself with the setup

The basic setup is described on the [MuonLab homepage](https://www.nikhef.nl/muonlab/) under the *Setup* tab. If you're using your own computer for data taking, make sure you have the muonlab [software installed](https://github.com/axion-alp-dm/muonlabdocs/wiki/Software-installation).

**Also make sure to document your observations, as these should be part of your final report / be mentioned in your poster.**

- [x] Describe the general working principal of the MuonLab detector. What's a scintillator? How does a PMT work?

### Setting the PMT voltage

#### Output voltage

We start by connecting the MuonLab Signal Analyzer box to the computer. Open the GUI (see the section titled GUI on [the software installation page](https://github.com/axion-alp-dm/muonlabdocs/wiki/Software-installation-and-running-the-GUI)) and try to connect to the box by choosing the correct device in the drop down menu (see also the *Screenshots* tab on the [MuonLab homepage](https://www.nikhef.nl/muonlab/)). Do not connect the PMT to the box just yet. 

To start the GUI, you have to follow these steps on the lab laptops:

1. Open a terminal
2. In the terminal, activate the correct `conda` environment:

```bash

conda activate muonlab
```

3. Switch to the correct directory:
```bash

cd muonlab
```

4. Start the GUI
```bash

python GUI/MuonLab_GUI.py --pmt R580
```

In the _Photo Multiplier Voltage_ tab of the GUI, you can adjust the high voltage supply to the PMT. Be careful: selecting a too high voltage might damage the PMT! Check the data sheet of the used PMT, a Hammamatsu R580 Tube, which is available [here](https://www.hamamatsu.com/us/en/product/optical-sensors/pmt/pmt_tube-alone/head-on-type/R580.html).

- [x] From the PMT data sheet, find the maximally allowed high voltage supply.

Next, use a Voltmeter to check the output voltage sent to the PMT. For the pin connection, see page 7 of [this pdf](https://www.nikhef.nl/muonlab/part6/Message_Protocol_MuonLab_III_v4.pdf). In our case, we're using what is called _PMT type 2_ in the pdf, so you should measure between pins 2 and 4.

- [x] What's voltage at the output pins does the minimum / maximum setting of the PMT voltage in the GUI correspond to?

Next, close the GUI, disconnect the Analyzer box from power, and use the DIN cable to connect the analyzer box to the two setups. Connect the BNC cables. Restart the GUI. 

### Setting the PMT voltage and threshold level

Once you restart the GUI and increase the voltage, you see how the counts per seconds increase. You can monitor the output pulse shapes in the *Waveform Channel 1* tab. 

However, it is more intuitive to take a look at the pulse shapes using an oscilloscope. Disconnect the BNC cables from the analyzer box and connect them to the oscilloscope. 

- [x] What do you observe on the oscilloscope screen? How do the PMT pulse shape change with the PMT voltage? 

Now, we want to set the PMT voltage and the threshold (in the *Threshould value* tab in the GUI) to sensibles value. We can estimate the maximum number of counts / s we could detect by considering the (energy and solid-angle integrated) muon flux at sea level and the dimensions of the detector. 

- [x] Using the dimensions of the scintillator at a zenith angle of $\theta = 0^\circ$, what is the maximum count rate you roughly expect? You can use the dimensions given in the drawing under the *Technical information* tab on the [MuonLab homepage](https://www.nikhef.nl/muonlab/). Note that the scintillator roughly takes up half the length of the total setup.  

Your count rate should definitely be _below_ your estimated rate. Also, not all muons will be detected due to the efficiency of your scintillator and your PMT. Look up the quantum efficiency of the your PMT in the [data sheet](https://www.hamamatsu.com/us/en/product/optical-sensors/pmt/pmt_tube-alone/head-on-type/R580.html) and recalculate your maximum number of counts per second. 

- [x] Now, set your PMT voltage to a value such that your count rate is below your estimate. You might want to check the pulses with an oscilloscope. Reasonable values should be around 150 mV for the threshold level and a PMT voltage 50-100 mV below the maximum value. 

## Ready for measurement

Confirm with your teacher that your selected trigger threshold and PMT voltage values make. Then, you're ready for measurement. You can measure the total hit rate, muon lifetime, and muon velocity at the same time, by hitting the start buttons in the individual tabs in the GUI. Please stop the recording of the waveforms. If you haven't specified a file name yet, the GUI will ask you once you hit the first start button where the output should be saved. Specify a path and file name and confirm. The data will continuously saved in a csv (comma separated value) file, so even in the unlikely case that the computer crashes the data won't be lost completely. 

- [x] Think about the placement of the two detectors. If you want to measure the muon velocity, how do have the place the detectors with respect to each other? Do you have to take any other measurement in order to determine the velocity?

Once everything is set up, you can start the measurement. At the very least, you should collect data for a couple of days to gather sufficient statistics. 

# Questions on muon detection in the detector

While the measurement is running, you should also work on the following questions on the general detection principle and the energy loss of the muons traversing the scintillator:

- [x] Describe the general characteristics of the energy losses of charge particles in matter.
- [x] What process is described by the Bethe equation?
- [x] How is the momentum $|\vec{p}|$ related to $\beta\gamma$?
- [x] At which momentum do we have the minimum of ionization in terms of the rest mass of a particle?
- [x] What's the reason for the increase of the ionization after the minimum (higher values of $\beta\gamma$)?
- [x] Why can't you - strictly speaking - apply the Bethe equation to electrons?
- [x] Which probability distribution governs the amount of energy lost in the detector?
- [x] How is this distribution different from a Gaussian distribution?
- [x] How does the mean energy loss, given by the Bethe equation, depend on the thickness of the detector? How does the most probable energy loss depend on the thickness?
- [x] Our scintillator is made of polymethylmethacrylate (PMMA). Using the values given by [the Particle Data Group (PDG) for PMMA](https://pdg.lbl.gov/2023/AtomicNuclearProperties/HTML/polymethylmethacrylate_acrylic.html), plot the Bethe equation (neglecting the $\delta$ term). Compare your results to the tabulated values also provided by the PDG. What's the most probable value of the energy loss?

# Data analysis

After the data taking is completed, you can proceed with the data analysis. You can find more details on the data analysis on [this page](https://github.com/axion-alp-dm/muonlabdocs/wiki/Data-analysis-with-maximum-likelihood-technique). 
