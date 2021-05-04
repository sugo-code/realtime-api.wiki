# Events

## Client side

### silo:join

Joins a socket.io room to receive the silo's readings
* Parameters: 
  * id: Integer

### silo:leave

Leaves a socket.io room, if Id is not specified leaves all the rooms the client is connected to
* Parameters: 
  * id: Integer (Optional)

## Server side
### reading:temperature

* Parameters: 
  * value: Double (C)

### reading:pressure

* Parameters: 
  * value: Double (hPa)

### reading:humidity

* Parameters: 
  * value: Double (g/m^3)

### reading:capacity

* Parameters: 
  * value: Double (0 to 100)
