  <!-- ================= SENSORES ================= -->

  <!-- IMU BMI270: alineada con el robot (el chip real está girado -90° en yaw) -->
  <link name="imu_link">
    <inertial>
      <mass value="0.001" />
      <inertia ixx="1e-7" ixy="0" ixz="0" iyy="1e-7" iyz="0" izz="1e-7" />
    </inertial>
  </link>
  <joint name="imu_link_joint" type="fixed">
    <parent link="base_link" />
    <child link="imu_link" />
    <origin xyz="0.059 0.001 0.055" rpy="0 0 0" />
  </joint>