# Using the DEBUG define
In order to test whether sketches are being properly loaded for both the metronome and tapper Arduinos, it is helpful to run through the steps of the setup procedure with the DEBUG global defined in GEMGlobals.h. This will enable the printing of various messages via the Serial interface, which can be monitored using the Serial Monitor.

Note that the Serial Monitor operates only for one USB port at a time. It is useful to have the Serial Monitor when uploading the sketch for each Tapper to verify that it has been assigned the correct ADDRESS for the I2C communications. When using DEBUG mode with the Metronome Arduino, the messages provide sufficient guidance to verify that the all of the tappers have been identified and connected as well as starting and stopping a sequence of metronome tones by:
1. issuing the command to transition the Metronome state (GEM_CURRENT_STATE) from the idle state (GEM_STATE_IDLE) to a running state (GEM_STATE_RUN): 4
2. issuing the command to start the run, i.e. the playing of metronome sounds and registering of taps (GEM_START): 1
3. issuing the command to stop the metronome tones (GEM_STOP) and enter the idle state: 0

# Via the Python GUI
1. Navigate to the GUI directory.
2. Invoke the GEM_adjust_vol.py script: `python GEM_example.py`
3. Enter an Experimenter ID (any string will do)
4. Append two letters to the Subject 1 ID entry