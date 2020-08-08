Below is the wiring diagram for the adaptive metronome, created in circuits.io (now tinkercad.com) by David Miranda (Case Western University). The Arduino in the top center is the Master (metronome); the remainder are the Slaves (tapping devices). The blue Potentiometer squares are subbed for force sensitive resistors (FSRs), as there aren't any FSR building blocks in that software. Please note that all Arduinos also had [Adafruit waveshields](https://www.adafruit.com/product/94) attached (for playing sound). Also note that, rather than connecting our system to 9V battery, we instead connected the Master Ardunio to a Macbook Pro to stream data in real time to our experimenters. 

![Wiring Diagram](https://github.com/janatalab/GEM/blob/dev-stateful/WiringDiagram.png)


Below are images of our actual set up in the lab. David Miranda built a custom box to house the circuit boards and a speaker for the metronome. 

![Photo of Arduinos](https://github.com/janatalab/GEM/blob/dev-stateful/Images/GEM_inBox_noSpeakers.jpg)

![Photo of box closed](https://github.com/janatalab/GEM/blob/dev-stateful/Images/GEM_boxCLosed_experimentSetUP.jpg)


For experiments in which participants could hear themselves, we attached speakers to each tapping Arduino. 

![Photo with individual speakers](https://github.com/janatalab/GEM/blob/dev-stateful/Images/GEM_inBox_speakers.JPG)