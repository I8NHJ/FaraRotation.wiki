#define CALLSIGN "  N5NHJ  "          // ATTENTION!: Max 9 characters<br>
#define GRID "EM13pc"                 // ATTENTION: Max 6 characters<br>
<br>
/* Serial Port Settings <br>#define CONTROL_PORT_MAPPED_TO &Serial<br>#define CONTROL_PORT_BAUD_RATE 115200<br>
<br>
/* Nextion Serial Port Settings <br>#define NEXTION_PORT_MAPPED_TO &Serial3<br>#define NEXTION_PORT_BAUD_RATE 115200<br>
<br>
/* PROGRAM FEATURES <br>// #define DIGITAL_OUTPUT<br>#define PWM_OUTPUT<br>#define SLOW_START_STOP<br>#define PTT_AUTOMATION<br>// #define EXTERNAL_REFERENCE<br>// #define ONE_ANTENNA  // NOT IMPLEMENTED YET<br>
<br>
/* OPTIONS CONFIGURATION <br>#define PWM_SPEED 255<br>#define SLOW_START_STOP_MIN 50<br>#define SLOW_START_STOP_DELAY 200<br>#define SLOW_START_STOP_STEPS 50<br>#define SLOW_START_STOP_PROXIMITY 3<br>
<br>
/* TIMING CONFIGURATION <br>#define POTS_READING_RATE 100         // Potentiometer reading loop timing (millisecs) Nextion timer refresh is set to 100ms<br>#define INFO_SENDING_RATE 1000        // Info broadcasting timing (millisecs)<br>#define STATUS_SENDING_RATE 250       // Info broadcasting timing (millisecs)<br>#define RTC_READING_RATE 1000         // RTC reading timing (millisecs)<br>#define PTT_CHECKING_RATE 200         // RTC reading timing (millisecs)<br>#define ACTION_LOOP_RATE 50           // Reaction loop timing (millisecs)<br>#define CONTROL_PORT_READ_RATE 500    // NOT IN USE<br>#define NEXTION_PORT_READ_RATE 250    // Command loop timing (millisecs)<br>
<br>
#define UTCDIFF 0                     // Time Difference between Real Time Clock and GMT