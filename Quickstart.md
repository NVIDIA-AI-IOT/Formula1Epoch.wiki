# Quickstart Guide

## Configuration

To drive your car, you will need to configure a few settings.

### Step One: Configure ROS to your IP

1. Connect to a wireless network (you can't go anywhere while connected to ethernet!)

2. Open a console and type `ifconfig`

3. Look for your IP. It is usually a large number with a few periods in between, for example: 216.3.128.12.
If you find the IP 127.0.0.1, that is not the correct one, so keep looking.
Once you have your IP, write it down or open a new terminal for the next step.

4. Type `gedit ~/.bashrc`

5. Scroll all the way to the bottom and look for a line reading `ROS_IP=`

6. Replace the IP after the equals sign with the IP you saved earlier.

### Step Two: Change the driving mode

1. Type `gedit ~/racecar-ws/src/racecar/racecar/scripts/joy_teleop.py` in console.

2. Scroll down to line 222. On the line, you should see a variable called "drivemode" being defined. Change the number it is being defined as according to which mode you want to drive in:

`drivemode = 0` puts it into autonomous mode.

`drivemode = 1` puts it into teleop mode. This mode is what you will need to collect data and/or drive it around for fun.

### Step Three: Restart your Jetson

Restart your Jetson. Sourcing .bashrc does not work so your changes won't take effect until you restart.

### Step Four: Connect on your controller

To connect your controller, press the Logitech button in the top middle. Do this **every time you start your car**

## Autonomous mode

1. Configure your car (See "Configuration")

2. CD into the Formula1Epoch directory with `cd Formula1Epoch`

3. Run the command `./runauto`. It may take up to two minutes to start moving. Errors **will ** show up, and those are fine. If nothing happens for a few minutes, see "Troubleshooting".

Once the car starts moving, unplug all the wires and put it on the ground and watch as it drives autonomously.
The default path is "left right left right" and so on, but can be changed by editing drive.py. For more information on editing drive.py, see the "navigation" page.

## Data collection mode

1. Configure your car (See "Configuration")

2. CD into the Formula1Epoch/datacollection directory with `cd Formula1Epoch/datacollection`

3. Run the command `./collectdata`. It may take up to two minutes to start moving. Errors **will ** show up, and those are fine. If nothing happens for a few minutes, see "Troubleshooting".

Once the car starts moving, unplug all the wires and put it on the ground and drive.
The default binding to the capture data button is the up button on the d-pad.

Once done collecting, the data you collected can be found in ~/Formula1Epoch/datacollection:

Joy data is in "joydata.txt"

***

Camera data is in the folder "camera":

timestamp.txt contains your image time stamps

The "images" folder contains all of your captured images

***

Lidar data is in the folder "lidar", in "lidar.txt"

## Troubleshooting

If your car does not run, there are a few things you can try to fix it:

1. Charge the VESC. If the VESC charge drops below a certain voltage, the car will not run.

2. Check the errors in the racecar terminal. If you see an error reading "could not open /dev/input/js0" mixed in with the white text near the beginning, you have not connected your controller. See step 4 of "Configuration".

2. Reconfigure. See "configuration".
