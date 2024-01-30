Welcome to the frc-2024-rex wiki!
1/24/24:
We ran into the issue where when we would run the robot in teleop the driverstation would crash and we would lose comms. 
We researched it on ChiefDelphi and found that it was a common problem in the new NI release. 
Observations:
* Robot looses comms after 10-15 seconds of teleop control
* Robot doesn't usually lose comms in auto (only looses comms like 1 in 50 times). 
->It is believed since auto doesn't have the constant stick controls rather it is just start the auto. 