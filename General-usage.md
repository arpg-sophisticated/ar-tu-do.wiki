This article covers only basic operation for more information please have a look at [[ Manual toad.sh ]].

After checking out, please enter the ```ros_ws`` directory and copy the configuration for the control script if you plan to use it (we do this here):

```cp -a toad.example toad.settings```

Now edit the file and change values to your needs following the documentation in the file. The most important launch files are:
- ```car_wallfollowing.launch```
- ```gazebo.launch```

For optional argument on these launch files (if you want to run them without ```toad.sh```, please have a look at the documentation inside that files.

# Simulation

To run the simulation: ```toad.sh system run```

To configure options at runtime, just run

```source ./devel/setup.bash && rosrun rqt_reconfigure rqt_reconfigure``` 

inside ```ros_ws```.

# Racing

Here you have two opportunities, with and without native ROS transport. ```USER@CARIP``` is the placeholder for your local user ```USER``` on the car with the IP ```CARIP```. ```PROJECTPATH``` stands for the directory containing ```ros_ws```-

## Launch over network with native transport ##

This is the preferred mode. To use it, you'll need to have a fully operating ROS system on the system, from where you're accessing the car (aka you can run the simulation locally).

First start ROS on the car:
```
ssh -XC USER@CARIP
cd PROJECTPATH/ros_ws
./toad.sh car remote
```

Now start the controller on your local system:
```
cd PROJECTPATH/ros_ws
./toad.sh car control
```

Have fun. To start RQT-Reconfigure run:
```
ssh -XC USER@CARIP
cd PROJECTPATH/ros_ws
source ./devel/setup.bash && rosrun rqt_reconfigure rqt_reconfigure
```

## Launch over network with ssh only

This is the alternative, but the latency is poor and the framerate low.
```
ssh -XC USER@CARIP
cd PROJECTPATH/ros_ws
./toad.sh car run
```

Have fun. To start RQT-Reconfigure run:
```
ssh -XC USER@CARIP
cd PROJECTPATH/ros_ws
source ./devel/setup.bash && rosrun rqt_reconfigure rqt_reconfigure
```

# Parameters of algorithms

Please have a look at [[ RQT Settings of Wallfollowing 5 and parameter optimization]] to gain more information about parameters.