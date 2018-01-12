# SerialSpoof
In GEMIO.py, GEMIOManager, GEMIOResource:
- uncomment 'self.com = SerialSpoof()'
- comment corresponding lines to serial.Serial above  

Set parameters in gem_example.py  
In Terminal, run gem_example.py  

Output will be written to file in specified data dir  

In Terminal, launch Julia. Remember that ; switches you between Julia and shell

```julia
#change directory to the location of GEMDataReader.jl (in the GUI sub-dir)
#then do the following:
!("." in LOAD_PATH) && push!(LOAD_PATH, ".")
using GEMDataReader

#convert the file "GEM_dataa.gdf" to csv in the same directory with the same filename
ifile = "/Users/laurenfink/Documents/Arduino/20180109/GEM_dataa.csv"
ofile = splitext(ifile)[1] * ".csv"
convert_file(ifile, ofile)
```

# Jupyter Notebook
All GEM analyses are written in Python, using Jupyter Notebook.  
If you don't have Jupyter, here are some [installation instructions].(http://jupyter.readthedocs.io/en/latest/install.html){:target="_blank"}.  

Once you have Jupyter, you can analyze your own tapping experiment data with our analysis methods. Simply:
- navigate to your terminal or shell.
- change directory to the location of our analysis files.
- type "jupyter notebook" to launch the Jupyter Notebook App, which will appear in a new browser window.
- load your own tapping data, rather than our simulated data. 