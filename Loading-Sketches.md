The Arduino .ino sketches must be loaded onto the Metronome and Tapper Arduinos. To upload the sketch:
1. select the target USB device under Tools->Port.

# Metronome

# Tapper
In order for each Tapper Arduino to be identified properly, it is necessary to change the ADDRESS definition in Tapper.ino for each Tapper before uploading the sketch to the Tapper:

#define ADDRESS 3

The constants should range from 0 to 3.