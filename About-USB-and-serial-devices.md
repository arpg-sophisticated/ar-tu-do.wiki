Important: Since we included the IMU, there are now 2 USB2Serial devices in the system. Please ensure that
- VESC is always detected as ttyACM0
- IMU as ttyACM1

On Ubuntu 16.04. we used a file in /etc/udev/rules.d to ensure that, after update to 18.04. we didn't need that anymore as the system detects the devices by the order of the USB plugs on the hub.