***
## RP Lidar APIs Documentation

###  Class constructor: Lidar()
**Description:** This class extends the `RPLidar` class defined in the `@tsofist\rplidar` package (driver core).

### connect()
**Description:** Creates a connection with the Lidar device.

**Parameters:** *None.*

**Returns:** *A Promise object with the connection to the device.* If the connection is successful a success message is returned with the path of the serial port to whom the Lidar is connected (the promise is resolved if the connection is successful). 

**Errors thrown:**  This method throws an error message if the device is already connected or if a connection error happens.

**Usage example:**

```
const Lidar  = require('Lidar')
const lidar = new Lidar()

try {
  const msg = await lidar.connect()
  console.log(msg)
} catch (e) {
  console.error(e)
}
```




