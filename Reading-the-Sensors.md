## The BitMask
You set which sensors to read (or log) through the BitMask. If Iterate is not check then the sensors in eth bit mask are all enabled for automatic updates (when values change) at the same time. If iterate is used then selected sensors are read in a round robin fashion.

The sensor bits are defined in the following enum:  
    
    public enum SensorIndexes
    {
        IR_SENSOR,  =1h
        HUMIDITY,   =2h
        BAROMETRIC_PRESSURE, =4h
        IO_SENSOR,   N/A as is tag input
        KEYS,      =10h
        OPTICAL,   =20h
        MOVEMENT,  =40h
        REGISTERS,     N/A
        NOTFOUND
    }
    
So 77h is bit mask for all sensors.  
1 would just be IR_SENSOR  
3 = 2 + 1 = IR_SENSOR and HUMIDITY  
21h = 20h + 1 = IR_SENSOR and OPTICAL (Luminosity)  
etc.  

## Reading Sensors
Whilst not in Logging Mode and a SensorTag has been connected through its advertisement, press [Read Sensors]  
See * [View of the running app in Iterative Read mode.](https://github.com/djaus2/CC2650SensorTag-CE/issues/1)
