# Overview
indi-allsky supports reading temperature sensors with SBCs like Raspberry Pi.

## Slots
Data is shared between the indi-allsky processes using a [multiprocessing Array](https://docs.python.org/3/library/multiprocessing.html#multiprocessing.Array]).  Each temperature sensor module supports a different number of sensors.  Some sensors only support temperature, others support temperature, humidity, pressure, etc.  The code will populate multiple slots of data based on the sensor type.


## DHT11/21/22
This sensor only requires a single pin and in some cases a pull up resistor.

Supports `temperature` and `humidity`