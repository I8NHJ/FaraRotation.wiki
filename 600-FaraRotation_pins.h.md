This file contains the configuration of the Arduino's pins based on the features and relative hardware.

If you are using an H-Bridge board and want to handle the ENABLE signals from the MCU, define the pins' number here.
You can ignore this configuration if you have the ENABLE signals activated/managed on the board itself.<br>
Those pins will be set HIGH when the program starts:<br>
#define rx_rotate_cw_enable 16<br>
#define rx_rotate_ccw_enable 17<br>
#define tx_rotate_cw_enable 18<br>
#define tx_rotate_ccw_enable 19<br>
<br>
This is the definition of the pins to control the rotation.<br>
If the Slow Start/Stop feature is enabled, those must be PWM-capable pins (2 to 13 and 44 to 46 for ATMEGA2560 REV 3).<br>
#define rx_rotate_cw_pwm 5<br>
#define rx_rotate_ccw_pwm 6<br>
#define tx_rotate_cw_pwm 7<br>
#define tx_rotate_ccw_pwm 8<br>
<br>
The same pins can be defined if you don't want to use the Slow Start/Stop feature but under a different definition.
PWM control or digital (ON/OFF) movement is defined in the FaraRotation_Settings.h file.<br>
#define rx_rotate_cw_dig 5<br>
#define rx_rotate_ccw_dig 6<br>
#define tx_rotate_cw_dig 7<br>
#define tx_rotate_ccw_dig 8<br>
<br>
The rotation angles (voltage from the potentiometer) are read from those analog pins.
At present time no other method has been implemented to read the rotation angle.<br>
#define rx_rotator_degs_pin A0<br>
#define tx_rotator_degs_pin A1<br>
<br>
If the PTT Automation has been enabled, the following pin is checked to control the PTT status and rotate the antennas from the RX to the TX position and back.<br>
#define ptt_automation 2<br>


 

