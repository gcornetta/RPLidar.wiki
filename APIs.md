***
## RP Lidar APIs Documentation

###  Class constructor: Lidar()
**Description:** This class extends the `RPLidar` class defined in the `@tsofist\rplidar` package (driver core).

**Usage example:**

```
const Lidar  = require('Lidar')
const lidar = new Lidar()
```

### connect()
**Description:** Creates a connection with the Lidar device.

**Parameters:** *None.*

**Returns:** *A Promise object with the connection status.* If the connection is successful a success message is returned with the path of the serial port to whom the Lidar is connected (the promise is resolved if the connection is successful). 

**Errors thrown:**  This method throws an error message if the device is already connected or if a connection error happens.

**Usage example:**

```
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

**Returns:** *A Promise object with the connection status.* If the disconnection is successful a success message is returned (the promise is resolved if the diconnection is successful). 

**Errors thrown:**  This method throws an error message if the device is already disconnected or if a disconnection error happens.

**Usage example:**

```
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

**Returns:** *A Promise object with the motor status.* If the command is successful a success message is returned (the promise is resolved if the command is successful). 

**Errors thrown:**  This method throws an error message if the device is not connected or if a command execution error happens.

**Usage example:**

```
try {
  const msg = await lidar.startMotor()
  console.log(msg)
} catch (e) {
  console.error(e)
}
```

### stopMotor()
**Description:** Stops spinning the Lidar.

**Parameters:** *None.*

**Returns:** *A Promise object with the motor status.* If the command is successful a success message is returned (the promise is resolved if the command is successful). 

**Errors thrown:**  This method throws an error message if the device is not connected or if a command execution error happens.

**Usage example:**

```
try {
  const msg = await lidar.stopMotor()
  console.log(msg)
} catch (e) {
  console.error(e)
}
```

### startScan()
**Description:** Starts scanning. For every sample acquisition an event `scan:sample` is generated. Sampled data can be captured using an event listener with the instance of the `Lidar` object:

```
lidar.on('scan:sample', (sample) => {
  console.log(sample)
})
```

**Parameters:** *None.*

**Returns:** *A Promise object with the scanning status.* If the command is successful a success message is returned (the promise is resolved if the command is successful). 

**Errors thrown:**  This method throws an error message if the device is not spinning (i.e., the motor is stopped) or if a command execution error happens.

**Usage example:**

```
try {
  const msg = await lidar.startScan()
  console.log(msg)
} catch (e) {
  console.error(e)
}
```

### stopScan()
**Description:** Stops scanning.

**Parameters:** *None.*

**Returns:** *A Promise object with the scanning status.* If the command is successful a success message is returned (the promise is resolved if the command is successful). 

**Errors thrown:**  This method throws an error message if the device is not spinning (i.e., the motor is stopped) or if a command execution error happens.

**Usage example:**

```
try {
  const msg = await lidar.stopScan()
  console.log(msg)
} catch (e) {
  console.error(e)
}
```

### delay(n: \<number\>)
**Description:** Generates an arbitrary delay of `n` milliseconds.

**Parameters:** `n`, type: `number` (the delay in milliseconds)

**Returns:** A resolved Promise object after the desired delay. 

**Errors thrown:** *None*.

**Usage example:**

```
// wait for one second
await delay(1000)
```

### getInfo()
**Description:** Gets device informations.

**Parameters:** *None.*

**Returns:** *A Promise object with the device info.* If the command is successful an object with the device information is returned (the promise is resolved if the command is successful). 

**Errors thrown:**  This method throws an error message if a command execution error happens.

**Usage example:**

```
try {
  const info = await lidar.getInfo()
  console.log(info)
} catch (e) {
  console.error(e)
}
```

### getScanSpeed(s: \<String\>)
**Description:** Gets the scan speed of the device (in RPM or Hz).

**Parameters:** `s`, type: `String`, default value: `rpm`, allowed values: `(rpm | hz)`. The speed format (revolutions per minutes or Hertz). **In the case of unknown speed format, the method will return the scan speed in RPM**.

**Returns:** *A Promise object with the device scan speed.* If the command is successful the scan speed is returned (the promise is resolved if the command is successful). 

**Errors thrown:**  This method throws an error message if the device is not scanning (i.e., if the `startScan()` method has not been previously invoked) or if a command execution error happens.

**Usage example:**

```
try {
  const speed = await lidar.getScanSpeed('hz')
  console.log(speed)
} catch (e) {
  console.error(e)
}
```

### getHealth()
**Description:** Gets a status code with device health (OK, warning, error).

**Parameters:** *None.*

**Returns:** *A Promise object with the device health.* If the command is successful the status code with device health is returned (the promise is resolved if the command is successful). 

**Errors thrown:**  This method throws an error message if a command execution error happens.

**Usage example:**

```
try {
  const health = await lidar.getHealth()
  console.log(health)
} catch (e) {
  console.error(e)
}
```

### getSampleRates()
**Description:** Gets an array with the device available sampling rates.

**Parameters:** *None.*

**Returns:** *A Promise object with the supported sampling rates.* If the command is successful an array with the sample rates supported by the device is returned (the promise is resolved if the command is successful). 

**Errors thrown:**  This method throws an error message if a command execution error happens.

**Usage example:**

```
try {
  const sample_rates = await lidar.getSampleRates()
  console.log(sample_rates)
} catch (e) {
  console.error(e)
}
```

### getScanModes()
**Description:** Gets the scan modes supported by the device.

**Parameters:** *None.*

**Returns:** *A Promise object with the supported scan modes.* If the command is successful an array with the scan modes supported by the device is returned (the promise is resolved if the command is successful). 

**Errors thrown:**  This method throws an error message if a command execution error happens.

**Usage example:**

```
try {
  const scan_modes = await lidar.getScanModes()
  console.log(scan_modes)
} catch (e) {
  console.error(e)
}
```