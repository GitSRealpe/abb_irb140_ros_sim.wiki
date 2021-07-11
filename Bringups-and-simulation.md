# Bringup and simulation
There are two options or environments to simulate the robot, RViz and Gazebo.
## RViz
The bringup in RViz offers a visualization of the robot description and its current state, be it just in simulation or the real robot.

Simply execute `roslaunch irb140_sim irb140_rviz.launch`, this will load the robot description in the ROS parameter server and it can be then visualized in the RViz gui with its current joint states, this will also execute the `joint-state-publisher-gui` so the joint angles can be set manually using sliders.
![](https://github.com/GitSRealpe/abb_irb140_ros_sim/blob/noetic/images/rviz.gif)
## Gazebo
Simply run `roslaunch irb140_sim irb140_gazebo.launch` to launch the robot description in the parameter server then simulate it in Gazebo, where the robot can interact with objects with simulated physics.

AQUI GIF DE Gazebo

The executed simulation has the robot with the designed gripper, positioned in the world origin of a custom Gazebo world