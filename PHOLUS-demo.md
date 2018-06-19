# How to run the PHOLUS demo

Set the XBot config file for centauro inside the CartesianInterface repo (currently on the _config_refactor_ branch):

```
set_xbot_config $ROBOTOLOGY_ROOT/external/CartesianInterface/xbotcore/configs/centauro_simple_example.yaml
```

Start gazebo:

```
roslaunch centauro_gazebo centauro_world.launch
```

Put the robot in the homing configuration:
```
rosservice call /HomingExample_switch 1
```

Once reached the home configuration stop the homing plugin and enable the ROS control of the robot:
```
rosservice call /HomingExample_switch 0
rosservice call /XBotCommunicationPlugin_switch 1
```

Start the centarlized cartesian server

```
roslaunch cartesian_interface cartesian_server.launch use_xbot_config:=true
```

Check on RViZ the two RobotModels -> **ci** prefix for the CartesianInterface control

Switch to wheeled motion controller
```
rosservice call /xbotcore/cartesian/load_controller "controller_name: 'WheeledMotion'" 
```

Possibly use the unicycle control
```
rosservice call /xbotcore/cartesian/pelvis/set_task_properties "control_mode: 'velocity' base_link: ''" 
rosrun centauro_tools unicycle_tracking __ns:=/xbotcore/cartesian _u_max:=1.0
```

Command the 2D pose in the space
```
rostopic pub /xbotcore/cartesian/unicycle/reference geometry_msgs/Pose2D "x: 0.0
y: 5.0
theta: 0.0" 
```





