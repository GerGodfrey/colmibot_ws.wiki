cd ~/Documents/colmibot_ws/src
ros2 pkg create colmibot_inspect --build-type ament_python \
  --dependencies rclpy sensor_msgs geometry_msgs std_msgs nav_msgs
cd ..
find src/colmibot_inspect -type f