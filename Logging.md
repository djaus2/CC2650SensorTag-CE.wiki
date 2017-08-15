* A log entry is entered every 15 seconds (4 per minute). The screen is cleared after about a screen full of data.  The screen entries are placed in reverse order, the last is at the top.
* The log is also  written to a file but entries are saved and written in bulk once per minute, as an appendage.  
 Log file is at:  
    \\\\Device IP Address\c$\Data\Users\DefaultAccount\Documents  
 Use IoTDashboard to open the Remote Share. 

## Logged Data
When in logging mode, press [Start Logging] to start, the display you get is:

119   MOVEMENT,OPTICAL,KEYS,BAROMETRIC_PRESSURE,HUMIDITY,IR_SENSOR  
119 1 [83]  (100) 1515190000151515  
119 2 [83]  (95) 1515190000151515  
119 3 [83]  (94) 1515180000151515  
119 4 [83]  (95) 1515190000151515  

### The First column 
Is the bit mask in decimal, which determines which sensors are enabled. This is set as a hex in the "Sensors Bit Mask[hex]" textbox. In this case 77h = 119  
See ["The Running App"](https://github.com/djaus2/CC2650SensorTag-CE/issues/1) Issue for a view of the textbox.

### The second column
Is the log entry number.

### The third column
Is the current Battery Level

### The fourth column
Is the total number of updates per 15 seconds (sum of all), typically 95

### The fifth column
Is the individual update counts, combined as a long number.   
Each sensor uses two digits: eg 1515190000151515 = 15,15,19,00,N/A,15,15,15  
The digits in pairs from the left are:
* Timer counts 
 = 15 as period 15 seconds
* Movement updates
 Typically 15 (1 update per second) 
* Luminosity updates
 Typically 19 (as default update rate for luminosity is higher)
* Button presses
 Normally zero if you press either or run a magnet past the left hand one) you will get two counts (pressed and unpressed),
* N/A As in bit mask is for a sensor input
* Barometric Pressure updates
 Typically 15 (1 update per second) 
* Humidity updates
 Typically 15 (1 update per second) 
* IR Sensor updates
 Typically 15 (1 update per second) 

## Note:
These values are update counts not actual values. Received data is validated according to:
* Must have the required number of bytes for the specific sensor data.
* Can't be zeroes unless its luminosity or key presses.

If received data is invalid, then the update isn't counted.

See [View of the running app in Logging Mode](https://github.com/djaus2/CC2650SensorTag-CE/issues/2)



