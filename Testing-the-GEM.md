# Using DEBUG defines
In order to test whether sketches are being properly loaded for both the metronome and tapper Arduinos, it is helpful to run through the steps of the setup procedure with the DEBUG global defined in GEMGlobals.h. This will enable the printing of various messages via the Serial interface, which can be monitored using the Serial Monitor.

# Via the Python GUI
1. Navigate to the GUI directory.
2. Invoke the GEM_adjust_vol.py script: `python GEM_example.py`
3. Enter an Experimenter ID (any string will do)
4. Append two letters to the Subject 1 ID entry