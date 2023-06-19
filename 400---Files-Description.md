To improve maintainability and readability, the code has been split into several files:

***

### Main Code
**FaraRotation.ino** &nbsp;&nbsp;&nbsp;&nbsp;Libraries, global variables, initialization, and the main loop.

**FaraRotation_InitSubs.ino** &nbsp;&nbsp;&nbsp;&nbsp;Initialization subroutines.

**FaraRotation_ActionSubs.ino** &nbsp;&nbsp;&nbsp;&nbsp;The core subroutines.

**FaraRotation_CommandProcessor.ino** &nbsp;&nbsp;&nbsp;&nbsp;Nextion commands processing subroutine.

**FaraRotation_NextionSubs.ino** &nbsp;&nbsp;&nbsp;&nbsp;Messages to the Nextion HMI.

**FaraRotation_SpatialOffset.ino** &nbsp;&nbsp;&nbsp;&nbsp;Spatial Offset and Faraday compensation routines.

***

### Libraries
**moon2.h** &nbsp;&nbsp;&nbsp;&nbsp;Header file

**moon2.cpp** &nbsp;&nbsp;&nbsp;&nbsp;c++ moon functions. Translated from the WSJT Fortran code by Pete VE5VA. (Thanks for making this code publicly available)!

***

### Settings, features, and definitions
**FaraRotation_Settings.h** &nbsp;&nbsp;&nbsp;&nbsp;Features and major settings are defined here.

**FaraRotation_Pins.h** &nbsp;&nbsp;&nbsp;&nbsp;Pins definition for the different functions.

**FaraRotation_Enums.h** &nbsp;&nbsp;&nbsp;&nbsp;Enumerators definition for the internal functions.

**FaraRotation_Commands.h** &nbsp;&nbsp;&nbsp;&nbsp;Definition of the commands sent by the Nextion serial interface.