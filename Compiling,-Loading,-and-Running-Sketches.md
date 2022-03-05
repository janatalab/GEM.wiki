The Arduino .ino sketches must be compiled and loaded onto the Metronome and Tapper Arduinos. The sketch is automatically compiled when issuing an Upload command. Note that various warnings may be thrown during compilation.

# Uploading the sketch
1. Select the target USB device under Tools->Port.
2. Sketch->Upload (Command-U)

# Tapper sketches
Note: In order for each Tapper Arduino to be identified properly, it is necessary to change the ADDRESS definition in Tapper.ino for each Tapper before uploading the sketch to the Tapper:

`#define ADDRESS 4`

The constants should range from 1 to 4.

# The setup() function
The setup() function is run automatically and immediately after:
1. A sketch has been uploaded
2. The Tools->Serial Monitor function (Shift-Command-M) is selected for the USB port that the Arduino is connected to
3. The reset button on the Arduino is pressed

After the setup() function executes, execution of the loop() function commences.

# Debugging
Debugging messages are sent to the Serial port if the DEBUG variable is defined in GEMConstants.h.
The DEBUG variable should be undefined in production mode.