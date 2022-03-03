The Arduino .ino sketches must be compiled and loaded onto the Metronome and Tapper Arduinos. 

# Compile the sketch
1. Select the sketch from the correct project: File->Sketchbook
2. Sketch->Verify/Compile (Command-R)
Note that various warnings may be thrown during compilation.

# Upload the sketch
1. Select the target USB device under Tools->Port.
2. Sketch->Upload (Command-U)

# Tapper sketches
Note: In order for each Tapper Arduino to be identified properly, it is necessary to change the ADDRESS definition in Tapper.ino for each Tapper before uploading the sketch to the Tapper:

#define ADDRESS 3

The constants should range from 0 to 3.