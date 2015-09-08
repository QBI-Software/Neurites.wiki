# QBI Software Project: Williams Neurite Synapse Analyser
* Code: Matlab
* Repository: https://github.com/QBI-Software/Neurites.git
* Developer: Liz Cooper-Williams, QBI (e.cooperwilliams@uq.edu.au)

## Instructions for installation:
1.	Download latest code from github:
* In a terminal window (eg. Mac Xterm), create a directory then type:
* `git clone https://github.com/QBI-Software/Neurites.git`
* NB If git is not installed, go to https://git-scm.com/downloads 
* Refresh (at a later date) with > git pull
2.	In Matlab, open directory and select ‘NeuritesApp.m’.  Either type filename in console window or select ‘Run’ from the Editor tab.  If not in current directory, Matlab allows you to change to that directory.  Output from the program can be monitored here.


## Usage Instructions:
1.	Load image file (tif or jpg) with Browse button. 
a.	Select whether white or black background (white is default).
b.	Image should be clear with a single color per cell (both cells in the image)
c.	Check the histogram has only two main peaks and view the popup of split cells – these are the two cells to be analysed and should correspond to the labels in Configuration: Cell 1 and Cell 2. If they are not cleanly separated with minimum breaks in neurites, then may need to adjust with ImageJ or Photoshop/illustrator.
2.	Load analysis files (csv): One for each cell as per configuration labels (change this before loading csv files).  The data is assumed to correspond to Tab 2 'Segment Points to Dendrites' in the excel datasheet –saved as a single csv file. Eg DSdata.csv and SBACdata.csv
3.	 If previously analysed, a configuration file will also be loaded (Neurites_config.csv).
4.	Check status message to see that cell data is correct.
5.	Draw region of interest (ROI) with ROI tool (select radio button in Actions->Image view) then click around image (polygon) and close.  If happy, double-click on the center and that should appear as a mask in the second pane. Redo if not happy!  This image is saved but will be overwritten so rename it to preserve analysis.
6.	Register CSV overlay – this is required for the analysis measurements otherwise just the regions will be detected with no measurements.
a.	Click on Register CSV – an overlay of the Cell1 should appear with corresponding CSV lines (messy blue).  This may need to be scaled and shifted along the X and Y axes.  It may help to use the ‘Image Tool’ which has a ruler and fine-grained pixel viewer.
b.	Enter values in ‘Configuration panel’ for:
i.	Scale (decimal, eg 2.4 ), 
ii.	Fit Tolerance (allows some pixels either side of the fit when doing analysis), 
iii.	ShiftX and ShiftY (number of pixels along X and Y axes, respectively – negative for shift to the right)
c.	Repeat with ‘Register CSV’ button until it looks correct – can use the Zoom tool to inspect.
d.	Save the configuration files with ‘Save Config’ – this saves in the same directory as the csv data and will be reloaded when the csv files are loaded.  So it should not be required for repeat analysis.
7.	All good so click ‘Identify Synaptic Regions’ for analysis.
8.	Results should show in the table and in the image panels.  Data is saved to file in the CSV directory. Rename this file if necessary as it will get overwritten.

 
 

