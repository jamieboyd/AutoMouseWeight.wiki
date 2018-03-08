## Welcome to the AutoMouseWeight wiki!

AutoMouseWeight is Raspberry Pi Python Program to automatically weigh and log weight data for individuals identified by RFID tags. It requires a load cell connected to an HX711 load cell amplifier, and an Innovations Design RFID tag reader (ID-3LA, ID-12LA, ID-20LA). AutoMouseWeight  was designed for mice, but it could be used for anything that can move and carry an RFID tag.

AutoMouseWeight uses the [HX711 C++ Python module](https://github.com/jamieboyd/GPIO_Thread) and the [RFIDTagReader](https://github.com/jamieboyd/RFIDTagReader). There is a [youTube movie](https://www.youtube.com/watch?v=cj43hAdYo34) demonstrating the electronics setup.

The basic setup of the electronics and hardware and use of the system to weight mice has been published in [this paper](https://www.sciencedirect.com/science/article/pii/S0165027017301218).
Automating mouse weighing in group homecages with Raspberry Pi micro-computers
Omid Noorshams, Jamie D. Boyd, and Timothy H. Murphy, Journal of Neuroscience Methods, 2017 Jun 15;285:1-5
This is an improved version of the software used in the paper.

The STL files included here were created by Omid Noorshams and are for 3D printing of a tunnel that rests on the load cell and related couplers, plus a holder for an ID-20LA. Their use is explained in the paper linked above. 

### Settings From Constants
At the top of AutoMouseWeight.py are some constants that need to be set before running the program.
### Settings for Running the Program
* kCAGE_NAME       cage name will be included in the name of the data files printed by AutoMouseWeight. 
* kCAGE_PATH       The file path where data files from each day will be saved.
* kDAYSTARTHOUR    The hour when a new file is created. Use 0 to start the file for each day at 12 midnight. Set to 7 to synch files to mouse day/night cycle. Set to 13 to do the file turnaround in the quiet of the afternoon.
* kTIMEOUTSECS     time in seconds to sleep in each pass through loop while witing for the RFID reader. 0.05 is fine
* kTHREADARRAYSIZE size of array used for threaded reading from load cell amplifier. The HX711 reads at 10 Hz so 200 points will record for 20 seconds. Mice typically pass through the weighing chamber within this time.
* kMINWEIGHT      cut off weight where we stop the scale from reading one it has dipped below

###Settings for GPIO pin numbers and scaling for HX711
* kDATA_PIN         The GPIO pin which is connected to the data pin of the HX711
* kCLOCK_IN         The GPIO pin which is connected to the clock pin of the HX711
* kGRAMS_PER_UNIT   Scaling of the load cell, in grams per raw A/D unit. For our setup, this was 7.14e-05

###Settings for RFID Reader
Note that the code as written only works with ID tag readers not RDM readers because of the reliance on the Tag-In-Range Pin which is used to generate an interrupt
* kSERIAL_PORT     The serial port used for the tag reader. Usually '/dev/serial0'
* kTIR_PIN         The GPIO pin which is connected to the Tag-In-Range pin of the Tag Reader

##Running AutoMouseWeight
Upon being started, AutoMouseWeight tares the scale, and opens a binary data file named for cage name and date. The program then loops forever collecting weight data whenever a tag is read by the Tag Reader. The program will close the existing file and start a new data file every 24 hours, synched to the kDAYSTARTHOUR constant. It can run constantly for many days at a time.

The basic program flow is as follows. Whenever a tag is read by the tag reader, the program records the tag ID number and the time, and starts the scale collecting weight data as fast as it can. This is done on a separate thread from the main program in C module. The scale keeps reading weights into the array until the array is full, or until the tag goes out of range and the scale reads leads than kMINWEIGHT, or until a different tag is read by the tag reader. The tag ID and the time stamp are then printed to the data file, followed by the contents of the data array up to the point where the scale was stopped.

The collection of data can be interrupted with ctrl-c. This brings up the ScaleRunner function which presents a text based menu with the following options:
* 0 to tare
* 1 to weigh once
* 2 for avg of 10 readings
* 3 to turn OFF the scale
* 4 to turn ON the scale
* 5 for threaded read
* 6 to quit ScaleRunner
* 7 to quit AutoMouseWeight program

This can be used for testing the scale at any time. It may be useful to tare the scale from time to time. With mice, for instance, bits of bedding may be deposited in the scale chamber. Taring the scale at the start of every day could be added to the program. Selecting 6 will quit the scaleRunner function and return to collecting weight data. Selecting 7 will exit the AutoMouseWeight program, first closing the currently open data file.

##AutoMouseWeight Data
Data files are in binary 32 bit floating point format. Weight data is written to the file as grams. Each run of weight data is prefaced by:
1) the last 6 digits of the RFID code, as a negative value to make it easy for analysis code to find the start of each run. Only the last 6 digits are written because that is the limit of the precision of a 32 bit floating point value. In practice, this limit has not proved to be a problem. 
2) the time in seconds since the start of the day, as set by the kDAYSTARTHOUR constant.

AutoMouseWeight Data files are named with kCAGE_NAME_4 Digit year_2 Digit Month_2 Digit Day, e.g., cage1_2017_06_04, and are saved in the location specified by kCAGE_PATH.

##AutoMouseWeight Data Analysis
