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
### parameter:reading

* Parameters: 
  * type: String (temperature, pressure, humidity, capacity)
  * value: Double (C, hPa, g/m^3, 0-100%)
  * active: Boolean (if type == capacity)

### parameter:threshold-reached

* Parameters: 
  * type: String (temperature, pressure, humidity, capacity)
  * offset: Double
  * value: Double (C, hPa, g/m^3, 0-100%)
