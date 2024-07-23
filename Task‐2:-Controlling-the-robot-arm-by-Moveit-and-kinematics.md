****Controlling the robot arm by Moveit and kinematics****
 
**1-Prerequisites:**
 
1-Moveit installed:
 
 `sudo apt-get install ros-noetic-moveit`
 
Install the MoveIt Package:

   **MoveIt package repository:** 

    cd ~/catkin_ws/src
    git clone https://github.com/smart-methods/arduino_robot_arm
    cd ~/catkin_ws
    rosdep install --from-paths src --ignore-src -r -y

Compile the workspace:

`catkin_make` 

 
****MoveIt controlling:****


    `roslaunch moveit_pkg demo.launch`

Launch the Gazebo simulation with MoveIt:

  `roslaunch moveit_pkg demo_gazebo.launch`
 
![‏‏لقطة الشاشة (60)](https://github.com/user-attachments/assets/ce2a3dc9-19f6-4ec2-891a-105e9bd0522b)

![‏‏لقطة الشاشة (61)](https://github.com/user-attachments/assets/38119cae-6303-472d-a8c9-d6a22fb67bd3)
 
![‏‏لقطة الشاشة (62)](https://github.com/user-attachments/assets/cffc44d4-71d7-4848-9158-e569bc6b0920)
 
![‏‏لقطة الشاشة (63)](https://github.com/user-attachments/assets/6a8d211d-1419-4b07-945a-ae6e7d118ef5)
