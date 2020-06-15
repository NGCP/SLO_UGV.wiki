## Hardware
To create our testbed on the RC truck, we loosely followed [this guide.](https://docs.px4.io/v1.9.0/en/frames_rover/traxxas_stampede.html)

## Pixhawk Configuration
We use QGroundControl to configure the Pixhawk. 
1. Once you have the hardware all set up, connect the Pixhawk to your computer (via micro-USB) and open the QGroundControl application, which should open to the Firmware Setup screen.
2. Select the Ardupilot Flight Stack. From the drop-down menu, **select ArduRover and proceed to update the firmware** onto the Pixhawk. This will enable the Pixhawk to read the commands from DroneKit as a rover, rather than a default aerial vehicle. 
3. Calibrate the vehicle in QGroundControl if necessary. 
4. [Arm the vehicle](https://ardupilot.org/copter/docs/arming_the_motors.html) before driving.
5. Confirm that everything is working by testing the vehicle with the DX8 Spectrum controller. You may have to bind the controller to the RC receiver connected to the PixHawk. Make sure that the steering and throttle cables are connected to the correct servo output pins on the Pixhawk.

Pixhawk LED status [reference](https://ardupilot.org/copter/docs/common-leds-pixhawk.html) for troubleshooting.

## Raspberry Pi Configuration
Follow [this guide](https://ardupilot.org/dev/docs/raspberry-pi-via-mavlink.html) to ensure your Raspberry Pi is ready to use with the Pixhawk.