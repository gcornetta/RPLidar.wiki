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

### disconnect()
**Description:** Closes the connection with the Lidar device.

**Parameters:** *None.*

**Returns:** *A Promise object with the connection to the device.* If the disconnection is successful a success message is returned (the promise is resolved if the diconnection is successful). 

**Errors thrown:**  This method throws an error message if the device is already disconnected or if a disconnection error happens.

**Usage example:**

```
const Lidar  = require('Lidar')
const lidar = new Lidar()

try {
  const msg = await lidar.disconnect()
  console.log(msg)
} catch (e) {
  console.error(e)
}
```

### startMotor()
**Description:** Starts spinning the Lidar (note that by default the Lidar is spinning until stopped).

**Parameters:** *None.*

**Returns:** *A Promise object with the connection to the device.* If the command is successful a success message is returned (the promise is resolved if the command is successful). 

**Errors thrown:**  This method throws an error message if the device is not connected or if a command execution error happens.

**Usage example:**

```
const Lidar  = require('Lidar')
const lidar = new Lidar()

try {
  const msg = await lidar.startMotor()
  console.log(msg)
} catch (e) {
  console.error(e)
}
```
