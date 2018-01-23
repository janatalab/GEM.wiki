# SerialSpoof
In GEMIO.py, GEMIOManager, GEMIOResource:
- uncomment 'self.com = SerialSpoof()'
- comment corresponding lines to serial.Serial above  

Set parameters in gem_example.py  
In Terminal, run gem_example.py  

Output will be written to file in specified data dir  

# Opening and reading .gdf files
In Terminal, launch Julia. 
If you don't have Julia or don't know where it's located, [this link](https://en.wikibooks.org/wiki/Introducing_Julia/Getting_started){:target="_blank"} will help.

```julia
# Change directory to the location of GEMDataReader.jl (in the GUI sub-dir)
# Remember that ; switches you between Julia and shell
# Then do the following:
!("." in LOAD_PATH) && push!(LOAD_PATH, ".")
using GEMDataReader

# Convert the file "GEM_test1.gdf" to .csv in the same directory with the same filename
ifile = "/Users/laurenfink/Documents/Arduino/20180109/GEM_test1.gdf"
ofile = splitext(ifile)[1] * ".csv"
convert_file(ifile, ofile)

# Note that a .json file containing all experiment meta-data will also be output in the same directory
```

# Jupyter Notebook
All GEM analyses are written in Python, using Jupyter Notebook.  
If you don't have Jupyter, here are some [installation instructions](http://jupyter.readthedocs.io/en/latest/install.html){:target="_blank"}.  

Once you have Jupyter, you can analyze your own tapping experiment data with our analysis methods. Simply:
- navigate to your terminal or shell.
- change directory to the location of our analysis files.
- type "jupyter notebook" to launch the Jupyter Notebook App, which will appear in a new browser window.
- load your own tapping data, rather than our simulated data. 

# Debugging with janata lab rig
- debug should only be defined in constants
- all arduino devices need to be plugged into usb port otherwise master is confused and doesn't start playing 
- check all FSRs (right now, #3 is glitchy)