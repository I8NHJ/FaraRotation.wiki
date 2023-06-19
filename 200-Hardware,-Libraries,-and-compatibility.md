The project has been designed around the Arduino platform.
The Arduino Mega 2560 Rev3 is the perfect choice in terms of I/O ports, memory, CPU performance, and EEPROM.
I'm not sure if the code fits on a smaller platform like the UNO.
The DUE can't be used because of the lack of EEPROM, but there are some external boards available.
I have a DUE and will test it in the future.
https://store-usa.arduino.cc/collections/boards/products/arduino-mega-2560-rev3

The Human-to-Machine Interface has been designed for the Nextion touchscreen display with a resolution of 800x480 dpi.
There are different models and sizes to choose from. Anyone of those works, given the design resolution.
https://nextion.tech/datasheets/
My choice was a 5" Capacitive with frame: https://www.amazon.com/gp/product/B0B95V94YY/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&th=1

To perform the moon, latitude, and longitude calculations, we need a Real Time clock board.
The DS3231 RTC boards are very common and inexpensive: https://www.amazon.com/dp/B09LLMYBM1/ref=dp_iou_view_item?ie=UTF8&psc=1
and are fully supported by the Adafruit RTC library: https://github.com/adafruit/RTClib

Based on your rotation motor of choice (DC, AC..) you need a motor driver board or a relay board.
A simple solution for 12V DC motor (including Yaesu rotors) which handles PWM for slow start/stop is an H-Bridge board like this: https://www.amazon.com/gp/product/B07BK1QL5T/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1
No software library is required.

 