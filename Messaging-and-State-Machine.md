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



