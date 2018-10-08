Items needed: 
* two stepper motor drivers, I used SainSmart CNC Micro-Stepping Stepper Motor Driver NEMA23 ST-M5045 2phase 4.5A 24-50V DC 256.  As with most stepper motor drivers it requires 0 - 5V.  
* Two NEMA23 270oz/in 2.8A 1/4″ Dual Shaft Stepper Motors (KL23H276-28-4B)
* Raspberry Pi
* 2 ULN2803 used to convert 3.3v Raspberry PI output to 5v needed to stepper motor drivers.
* Solid State Relay. Controls power on so raspberry pi turns on power to drivers and motors.  If controllers turn on without pins set correctly on Raspberry Pi, stepper motors would start moving randomly.
* Two lever switches.  Us to set limits on Alt axis.  Should disable motor controllers.
