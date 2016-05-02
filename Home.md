# Ratiometric Imaging plugin for uManager

This is Java application, designed for CCD/CMOS camera-based fluorescence measurements.

## Features

1.	Automated experimental flow. Describe experimental stages once. Then, put your sample, press Start and wait.
2.	Automatic management of experimental data/labnotes storage. All naming, saving, comment templating is done automatically.
3.	Designed with ratiometric imaging tasks in mind.
4.	Online and offline analysis of fluorescence in ROIs with automatic background correction.
5.	Works on Windows, expected (but not tested) to work on MacOS.


##Requirements
	
1.	Works within uManager 2.0 framework (https://micro-manager.org/) as a plugin (based on API 2.0)
2.	Requires either LPT port or other digital state device (e.g. NI card with digital outs) to control Sutter filter wheel.

##Instructions to compile and run

1.	JDK 1.6 (for uManager plugins) and Netbeans 8+/JDK1.7+ installed. This is a Netbeans project, and is expected to compile without problems.
2.	If you don’t have experience in writing plugins for uManager, please read this and this before trying to compile the project. 
3.	In order to use the plugin, place RMI2.jar to \Micro-Manager-2.0beta\mmplugins
4.	Place org-jdesktop-layout.jar and swing-layout-1.0.4.jar to \Micro-Manager-2.0beta\plugins\Micro-Manager

###Enjoy and contribute!

