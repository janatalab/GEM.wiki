# Standard header and styling to be used in all GEM code for unification and clarity
#### Lauren Fink, July 2017

## Header Structure
- Title
- Description
- Dependencies
- Author(s)
- Created
- Last Modified
- Active Flag
- Contact
- GEM project details (brief)
- Repo link  

If still actively being developed, keep a modification log and/or TODO list in the file

### Example
############################################################################################################################
GEMGUI.py  

Python code for building the graphical user interface (GUI) used in GEM experiments. The main loop to generate the GUI should be run from a separate file containing GEM preset parameters (e.g. alpha values to use, metronome tempo, data directory, etc.). For example, see gem_example.py. This code also relies on GEMIO.py which handles communication between python and Arduino as well as data output.  

Authors: Lauren Fink & Prescott Alexander  

Created: 27 May 2017
Last Modified: 06 July 2017
Status: Active  

License: [insert license info]  

For requests of enhancement or bug reports, please write to lkfink@ucdavis.edu or open an issue on our Github project page: https://github.com/janatalab/GEM/issues

GEM Project Information:
The Groove Enhancement Machine is funded through the National Academies Keck Futures Initiative (NAFKI) and led by Petr Janata at UC Davis. The GEM consists of a set of Arduinos that communicate with each other and with a computer running experiment control software written in Python. There is one "master" Arduino that functions as the adaptive metronome and communicates with the computer. The other Arduinos, one for each participant, are connected to the master and to force-sensitive resistors (FSRs) to register participant tapping. For more information about the project visit: github.com/janatalab/GEM

Modification log:
- 13 June 2017 - LF refactored to use presets file, rather than give user preset control through GUI
- etc.  

TODO:
- parse incoming data and plot in data viewer
- etc. 
############################################################################################################################

## Style Conventions


### Banners (for code organization)  

================================
Header 1 
================================  

Header 2 -----------------------  


### Comments  
Please comment code adequately and make any notes using "NOTE: "  indicator. 
If you want to insert to-do items into the code, use "TODO: " indicator.
 