# Features
A few definitions:  
- Sensor status: black = 0, or white = 1  
- Sound collection: a list of sounds, each associated to a sensor/circular track. A sounds collection is selected by pushing a button or some other type of physical input (e.g. capacitive sensing pin).

We have three types of sounds, implemented as follows:

**Single sample sounds (a sound file)**

Play the sound when the status changes from 0 to 1. Stop the sound when the status changes from 1 to 0. The status has changed if `newColor` and `oldColor` are different. This is done in if-statements for each sensor.
Sound files are called using the Sound library.

**Repeated sample sounds (a sound file, repeated, WrapBeats-style)**

While `newColor` is equal to 1, play the sound with a delay of `soundDelay`, repeating it until `newColor` is 0.

**Continuous, generated sounds**

_We need to find a way to generated sounds in Processing -- look into the Sound library._

### Arrays ###
`numberOfSensors`: integer number of sensors.  
`sensors`: holds sensor values. Length: numberOfSensors.  
`newColors`: holds detected color. Length: numberOfSensors. Initialized to all 1s.  
`oldColors`: holds the previous color. Length: numberOfSensors.  
`collection`: holds the array of SoundFiles. Length: numberOfSensors.  

# Code snippets
### Global definitions ###
Import libraries; initialize some variables to process serial input
```processing
import import processing.sound.*;
import processing.serial.*;

int end = 10;    // the number 10 is ASCII for linefeed (end of serial.println)
String serial;   // declare a new string called 'serial' 
Serial port;     // The serial port, this is a new instance of the Serial class (an Object)
```
Declare SoundFile variables for different sounds. 
```processing
SoundFile sound1;
SoundFile sound2;
etc.

TriOsc triangle;
etc.

//define integer numberOfSensors
int numberOfSensors = 10;
//initialize configuration array which will contain audio sample objects
SoundFile [] collection = new SoundFile[numberOfSensors];

//create collections arrays
SoundFile [] collection1 = {SAMPLE SOUNDS};
etc.

//create color arrays
int [] newColors = {1, 1, 1, 1, 1, 1, 1, 1, 1, 1};
int [] oldColors = {1, 1, 1, 1, 1, 1, 1, 1, 1, 1};
```
Declare some global variables, as necessary.  
`threshold` is the variable for the difference between white and black (somewhere between 0 and 1024).  
`soundType` is the variable that will hold the sound type (1, 2, or 3 -- see above).

### Setup ###
####Load sound files, open serial ports etc.####
```processing
void setup() {
  
  //initialize SoundFile objects
  sound1 = new SoundFile(this, "sound1.wav");
  sound2 = new SoundFile(this, "sound2.wav");

  //initialize generated sound objects
  triangle = new TriOsc(this);
  etc.

  //serial reading code
  //when testing, this next line should be the ONLY line to cause an error: ArrayIndexOutOfBoundsExcpetion: 0
  port = new Serial(this, Serial.list()[0], 9600); // initializing the object by assigning a port and baud rate (must match that of Arduino)
  port.clear();  // function from serial library that throws out the first reading, in case we started reading in the middle of a string from Arduino
  serial = port.readStringUntil(end); // function that reads the string from serial port until a println and then assigns string to our string variable (called 'serial')
  serial = null; // initially, the string will be null (empty)
  
} //end setup
```
Remember to initialize `soundType` to some default value.

###Draw###
####Get serial data and parse it####
```processing
void draw() {
 
  //if there is data coming from the serial port read it/ store it
  while (port.available() > 0) { 
    serial = port.readStringUntil(end);
  } //end while
  
  //if the string is not empty, do this
  if (serial != null) { 
    //sensor input from Arduino, each value is separated and split depending on the ','
    //and then saved in separate cells of the array so we can access each 
    String[] serialInput = split(serial, ','); 
        
    //convert the string inputs that are stored in the serialInput array to ints so we can use them numerically
    //convert the string inputs that are stored in the serialInputInt array, which will then be further decomposed
    serialInputInt = int(serialInput);
    
    //create infrared sensor array
    int[] irSensors = new int[numberOfSensors];
    arrayCopy(serialInputInt, 0, irSensors, 0, numberOfSensors);
```
#### Determine sound type ####
This depends on the physical device we use to allow users to select their sound type. Possibilities include buttons or capacitive sensing.

#### Determine color and play sounds ####
```processing
for (int x = 0; x++; x <= numberOfSensors) {

    //determine color, update oldColor and newColor
    oldColors[x] = newColors[x];//oldColor is now equal to the previous value of newColor
    if(sensors[x] <= threshold) //if sensor value below threshold, color is white
        newColors[x] = 1;
    else                        //otherwise, color is black
        newColors[x] = 0;
```
#### Playing Sound type 1 ####
```processing
    //play sounds
    if(soundType == 1) {         //if single sounds
        if(newColors[x] - oldColors[x] == -1) //if we have gone from white to black, 
            collection[x].play();             //play sound
        if(oldColors[x] - newColors[x] == -1) //if we have gone from black to white,
            collection[x].stop();             //stop sound (OPTIONAL)
    } //end if
```

#### Playing Sound type 2 ####    
```processing
    if(soundType == 2) {                //if repeated sounds
        if(newColor[x] == 1) {          //if the color is black
            configuration[x].play();    //play the sound, allow for a momentary delay. 
            delay(delay_num);           //As processing loops back around, the sound should repeat.
        } //end if
    } //end if
```

#### Playing Sound type 3 ####
```processing
    if(soundType == 3) {
        if(newColors[x] - oldColors[x] == -1)     //if we have gone from white to black, 
            triangle.play(freq, amp);             //play sound
        if(oldColors[x] - newColors[x] == -1)     //if we have gone from black to white,
            triangle.stop();                      //stop sound
    } //end if
```