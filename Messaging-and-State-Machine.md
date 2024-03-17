assuming we all know the master's MAC. 

Master messages: 
- announce timer to client
- Request calibration times from client
- request battery status from client // can be done with a second "master" kind of device for debug reasons
- announce geometric position and number assignment to client
- broadcast animation request


Client messages: 
- send "online and here's my mac" to master

- send number of calibration times to master
- send calibration time to master
- send battery status to master / second master


Client turns on: 
- client announces mac to master
- master announces timer to client. 
if client is already known and calibration has happened: 
- - assume that client has been calibrated and send geometric position to client
- client sends "timer received" to master and turns into "wait for calibration request

Client is in "wait for calibration request"
- audio peaks are recorded with exact time
- master determines based on clients how many seconds it will take for all calibrations. assuming 1 sec per calibration. determines "offset when to start"
- master sends "send me calibration data for ping 1...x" request to client 1...x
- client sends calibration times for each request and waits for confirmation with final geoposition
- master calculates geoposition, sends to client and says "go into sleep until time offset x" 

All clients are calibrated
- master sends calibration blink pattern
- what to do if not all lights work: set master to recalibrate.
- attach master to laptop for output or use liligo t-display
- should master log to SD-Card? (yes, probably)


system is running: 
- master needs clock. master then sends offset for deep sleep to all clients

system wakes up from deep sleep: 
- master broadcasts commands for animation patterns

Every hour: 
- clients turn on for 30 seconds
- Master sends timer calbration


Idea: 
- attach esp32 to laptop and send "send me telemetry" request to master
- esp32 attached to laptop can also ask for telemetry from client
- can esp32 with screen be used for this?




