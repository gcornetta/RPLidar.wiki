***
## RP Lidar APIs Documentation

###  Class constructor: Lidar()
**Description:** This is simply a wrapper around the `RPLidar` object defined in the `@tsofist\rplidar`package with the driver core

### core()
**Description:** *Getter method**

**Returns:** *A JavaScript object with the core device driver.*



### readADCDifferential(chP, chN, pga, sps)
1. `chP`: the positive channel
2. `chN`: the negative channel
3. `pga`: the programmable gain of the ADC
4. `sps`: the number of samples per second


Gets a differential ADC reading from channels `chP` and `chN` in mV. The `pga` must be given in mV. Refer to the IC datasheet for the supported values.



