## BitMask
You set which sensors to read (or log) through the BitMask. If Iterate is not check then the sensors in eth bit mask are all enabled for automatic updates (when values change) at the same time. If iterate is used then selected sensors are read in a round robin fashion.

The sensor bits are defined in the following enum:  
           public enum SensorIndexes
            {
                IR_SENSOR,  =1h
                HUMIDITY,  =2h
                BAROMETRIC_PRESSURE, =4h
                IO_SENSOR,   Is output
                KEYS,  =10h
                OPTICAL, =20h
                MOVEMENT, 40h
                REGISTERS,
                NOTFOUND
            }

So 77h is bit mask for all.
1 would just be IR_SENSOR etc.
