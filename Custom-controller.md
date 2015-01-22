***Best practices for developing additional controllers***
- you will need to pass throttle information to AvrMiniCopter on regular basis; there is a grace period of 1000ms (1 sec) if a throttle information does not arrive during this time AvrMiniCopter will feed idle PWM signal to all motors

- controller request (yaw, pitch, roll, throttle) should not be send more often than every 50ms, otherwise buffer overflow might occur. Good practice is to consolidate all the requests into a single packet and send it out every >=50ms

- throttle messages should be directly passed from the controller to AvrMiniCopter (no proxies should be used)
	- this is to ensure that if the controller malfunctions or disconnects, AvrMiniCopter will stop receiving throttle information

- for altitude hold to work, the throttle still needs to be passed to AvrMiniCopter (this ensures that the controller is stil functioning correctly)

- AvrMiniCopter cannot infer when user panic occurs and as such the controller should have adequate implementation of such behaviour, i.e. some users expect to have alt hold switched off when throttle is put to minimum or maximum value
