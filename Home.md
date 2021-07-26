LABSIR Bin Picking ROS Simulation packages
--------------------------------------------
This a set of ROS packages for simulating the ABB IRB140 robot for a Pick and Place task, mainly for academic purposes. Aimed to the students of Robotics in the National University of Colombia.

Each package contains different functionalities, some of them require the use of the others packages, so its recommended to download or install all of them as a whole.<br>

Please follow each section to understand the installation and use of each of its components

<ul>
 <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/1.-Installation">Installation</a>
   <ul>
      <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/1.-Installation#required-ros-packages">Required ROS packages</a></li>
        <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/1.-Installation#gazebo-sim">Gazebo Sim stuff</a></li>
        <ul>
          <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/1.-Installation#gazebo-joint-mimic-plugin">Joint mimic</a><br></li>
          <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/1.-Installation#ycb-gazebo-props">YCB Props</a><br></li>
          <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/1.-Installation#pick-plugin">Pick Plugin</a><br></li>
        </ul>
    </ul>
 </li>
 <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/2.-Bringups-and-simulation">Bringup and simulation</a>
  <ul>
   <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/2.-Bringups-and-simulation#rviz">RViz</a></li>
   <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/2.-Bringups-and-simulation#gazebo">Gazebo</a></li>
  </ul> 
 </li>
 <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/3.-Moveit-config-package">Moveit config package</a>
  <ul>
    <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/3.-Moveit-config-package#moveit-setup-assistant">Moveit Setup Assistant</a>
    <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/3.-Moveit-config-package#self-collisions">Self_collisions</a>
    <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/3.-Moveit-config-package#planning-groups">Planing Groups</a>
    <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/3.-Moveit-config-package#robot-poses">Robot Poses</a>
    <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/3.-Moveit-config-package#ros-controllers">ROS Controllers</a>
    <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/3.-Moveit-config-package#configuration-files">Configuration Files</a>
  </ul>
 </li>
 <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/4.-Moveit-demos">Moveit! demos</a>
  <ul>
   <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/4.-Moveit-demos#rviz-moveit-demo">RViz Moveit demo</a></li>
   <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/4.-Moveit-demos#gazebo-sim-moveit-demo">Gazebo sim Moveit demo</a></li>
  </ul>
 </li>
 <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/5.-Moveit-API">Moveit API</a>
  <ul>
   <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/5.-Moveit-API#robot-commander">Robot Commander</a>
    <ul>
     <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/5.-Moveit-API#joint-commander">Joint Commander</a></li>
     <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/5.-Moveit-API#pose-commander">Pose Commander</a></li>
     <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/5.-Moveit-API#path-commander">Path Commander</a></li>
    </ul>
   </li>
   <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/5.-Moveit-API#using-rqt-to-publish-to-robot_commander-topics">Using rqt to publish to robot_commander topics</a></li>
   <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/5.-Moveit-API#using-python-to-publish-to-robot_commander-topics">Using Python to publish to robot_commander topics</a></li>
  </ul>
 </li>
 <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/6.-Pick-and-Place-Demo">Pick and Place demo</a>
  <ul>
   <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/6.-Pick-and-Place-Demo#start-the-simulation">Start the simulation</a></li>
   <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/6.-Pick-and-Place-Demo#run-the-pick-routine-script">Run the pick routine</a></li>
  </ul>
 </li>
 <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/7.-Deployment-in-a-real-Robot">Deployment in a real robot</a>
 <ul>
  <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/7.-Deployment-in-a-real-Robot#connecting-with-ros-to-the-robot">Connecting with ROS to the controller</a></li>
  <li><a href="https://github.com/GitSRealpe/abb_irb140_ros_sim/wiki/7.-Deployment-in-a-real-Robot#using-moveit-with-the-real-robot">Using Moveit with a real robot</a></li>
 </ul>
</li>
</ul>

Made in:
<p align="center"><img src="https://github.com/GitSRealpe/abb_irb140_ros_sim/blob/noetic/images/unal.png"></p>
<p align="center"><img width="75%" src="https://github.com/GitSRealpe/abb_irb140_ros_sim/blob/noetic/images/labsir.jpeg"></p>

**Author:** Sebastian Realpe Rua, mainly for use in the National University of Colombia robotics lab: **LABSIR**.