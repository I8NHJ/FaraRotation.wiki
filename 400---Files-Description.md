To improve maintainability and readability, the code has been split into several files:

***

### Main Code
**FaraRotation.ino** &nbsp;&nbsp;&nbsp;&nbsp;Libraries, global variables, initialization, and the main loop.<br>**FaraRotation_InitSubs.ino** &nbsp;&nbsp;&nbsp;&nbsp;Initialization subroutines.<br>**FaraRotation_ActionSubs.ino** &nbsp;&nbsp;&nbsp;&nbsp;The core subroutines.<br>**FaraRotation_CommandProcessor.ino** &nbsp;&nbsp;&nbsp;&nbsp;Nextion commands processing subroutine.<br>**FaraRotation_NextionSubs.ino** &nbsp;&nbsp;&nbsp;&nbsp;Messages to the Nextion HMI.<br>**FaraRotation_SpatialOffset.ino** &nbsp;&nbsp;&nbsp;&nbsp;Spatial Offset and Faraday compensation routines.

***

### Libraries
**moon2.h** &nbsp;&nbsp;&nbsp;&nbsp;Header file<br>**moon2.cpp** &nbsp;&nbsp;&nbsp;&nbsp;c++ moon functions. Translated from the WSJT Fortran code by Pete VE5VA.<br>(Thanks for making this code publicly available)!

***

### Settings, features, and definitions
**FaraRotation_Settings.h** &nbsp;&nbsp;&nbsp;&nbsp;Features and major settings are defined here.<br>**FaraRotation_Pins.h** &nbsp;&nbsp;&nbsp;&nbsp;Pins definition for the different functions.<br>**FaraRotation_Enums.h** &nbsp;&nbsp;&nbsp;&nbsp;Enumerators definition for the internal functions.<br>**FaraRotation_Commands.h** &nbsp;&nbsp;&nbsp;&nbsp;Definition of the commands sent by the Nextion serial interface.

***

### NEXTION files.
**FaraRotation.HMI**&nbsp;&nbsp;&nbsp;&nbsp;The source file of the Nextion GUI. (Nextion Editor 1.65.1 https://nextion.tech/nextion-editor/)
**FaraRotation.tft**&nbsp;&nbsp;&nbsp;&nbsp;The compiled file valid for the NX8048P050-011R or NX8048P050-011C.