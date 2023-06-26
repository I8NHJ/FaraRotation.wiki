Your default Callsign and Grid.<br>
They can be modified from the Config page and saved in EEPROM.<br>
Make sure not to exceed the maximum length otherwise strange things can happen:<br>
_#define CALLSIGN "  N5NHJ  "          // ATTENTION!: Max 9 characters<br>_
_#define GRID "EM13pc"                 // ATTENTION: Max 6 characters<br>_
<br>
Serial/Control port definition if you need to look at debug messages:<br>
_#define CONTROL_PORT_MAPPED_TO &Serial<br>_
_#define CONTROL_PORT_BAUD_RATE 115200<br>_
<br>
Nextion Serial Port Settings. For the Mega 2560 follow this Pins reference table:<br>
&nbsp;&nbsp;Serial 0: 0 (RX) and 1 (TX)<br>
&nbsp;&nbsp;Serial 1: 19 (RX) and 18 (TX)<br>
&nbsp;&nbsp;Serial 2: 17 (RX) and 16 (TX)<br>
&nbsp;&nbsp;Serial 3: 15 (RX) and 14 (TX)<br>
_#define NEXTION_PORT_MAPPED_TO &Serial3_<br>
_#define NEXTION_PORT_BAUD_RATE 115200_<br>
<br>
Enabling and Disabling PROGRAM FEATURES: **(You want to activate only one of the following two definitions)**<br>
_#define DIGITAL_OUTPUT_&nbsp;&nbsp;Uncomment this if you want to use ON/OFF like motor drivers (Relays..).<br> 
_#define PWM_OUTPUT_&nbsp;&nbsp;Uncomment this if you want to use PWM-capable motor drivers.<br>
<br> 
_#define SLOW_START_STOP_&nbsp;&nbsp;Uncomment this if you want to activate the slow start/stop feature over PWM-capable pins. Only works if PWM_OUTPUT is enabled.<br>
_#define PTT_AUTOMATION_&nbsp;&nbsp;Uncomment this if you want to activate the PTT automation feature.<br>
_#define EXTERNAL_REFERENCE_&nbsp;&nbsp;Uncomment this if you need a more accurate and stable reading of the potentiometers. Provide the 5V reference to the VREF pin.<br>
_#define ONE_ANTENNA_&nbsp;&nbsp;(NOT FULLY IMPLEMENTED YET) Uncomment this to have only the RX (or single) antenna/array controls on the Nextion GIU.<br> 
<br>
PWM AND SLOW START/STOP CONFIGURATION<br>
_#define PWM_SPEED 255_&nbsp;&nbsp;Max speed for a PWM controlled drive (0 to 255)<br>
_#define SLOW_START_STOP_MIN 50_&nbsp;&nbsp;Min speed for the slow start/stop feature<br>
_#define SLOW_START_STOP_DELAY 200_&nbsp;&nbsp;Duration of the ramp-up, slow-down loop to control the slow start/stop feature<br>
_#define SLOW_START_STOP_STEPS 50_&nbsp;&nbsp;Increments or decrements of the speed for each loop<br>
_#define SLOW_START_STOP_PROXIMITY 3_&nbsp;&nbsp;Distance from the target for starting the slow start/stop loop (Degrees)<br>
<br>
TIMING CONFIGURATION FOR MAJOR ACTIONS AND LOOPS<br>
_#define POTS_READING_RATE 100_         // Potentiometer reading loop timing (millisecs) Nextion timer refresh is set to 100ms<br>
_#define INFO_SENDING_RATE 1000_        // Info broadcasting timing (millisecs)<br>
_#define STATUS_SENDING_RATE 250_       // Info broadcasting timing (millisecs)<br>
_#define RTC_READING_RATE 1000_         // RTC reading timing (millisecs)<br>
_#define PTT_CHECKING_RATE 200_         // RTC reading timing (millisecs)<br>
_#define ACTION_LOOP_RATE 50_           // Reaction loop timing (millisecs)<br>
_#define CONTROL_PORT_READ_RATE 500_    // NOT IN USE<br>
_#define NEXTION_PORT_READ_RATE 250_    // Command loop timing (millisecs)<br>
<br>
#define UTCDIFF 0                     // Time Difference between Real Time Clock and GMT