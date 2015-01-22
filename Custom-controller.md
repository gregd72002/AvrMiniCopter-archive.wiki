***Best practices for developing additional controllers***
- you will need to pass throttle information to AvrMiniCopter on regular basis; there is a grace period of 1000ms (1 sec) if a throttle information does not arrive during this time AvrMiniCopter will feed idle PWM signal to all motors

- controller request (yaw, pitch, roll, throttle) should not be send more often than every 50ms, otherwise buffer overflow might occur. Good practice is to consolidate all the requests into a single packet and send it out every >=50ms

- throttle messages should be directly passed to AvrMiniCopter (without the use of any proxies)
	- this is to ensure that if the controller malfunctions or disconnects AvrMiniCopter stops receiving throttle information

- for altitude hold to work and be engaged the throttle information needs to be send on regular basis; otherwise AvrMiniCopter assumes a malfunction occurred and will feed an idle PWM signal to all motors

- AvrMiniCopter cannot infer when user panic occurs and as such the controller should have adequate implementation of such behavior, i.e. some users expect to have alt hold switched off when throttle is put to minimum or maximum value
