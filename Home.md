  <!-- ================= GAZEBO (RViz ignora todo lo de abajo) ================= -->
  <gazebo reference="CLM_Llanta60mmD_1"><mu1>1.0</mu1><mu2>1.0</mu2></gazebo>
  <gazebo reference="CLM_Llanta60mmD_2"><mu1>1.0</mu1><mu2>1.0</mu2></gazebo>
  <gazebo reference="CLM_RuedaLoca_1"><mu1>0.0</mu1><mu2>0.0</mu2></gazebo>
  <gazebo reference="CLM_RuedaLoca_2"><mu1>0.0</mu1><mu2>0.0</mu2></gazebo>

  <gazebo>
    <plugin filename="gz-sim-diff-drive-system" name="gz::sim::systems::DiffDrive">
      <left_joint>Motorreductor_37D_con_encoder_2__CLM_Llanta60mmD_1</left_joint>
      <right_joint>Motorreductor_37D_con_encoder_1__CLM_Llanta60mmD_2</right_joint>
      <wheel_separation>0.174</wheel_separation>
      <wheel_radius>0.03</wheel_radius>
      <max_linear_velocity>0.5</max_linear_velocity>
      <max_angular_velocity>3.0</max_angular_velocity>
      <topic>/cmd_vel</topic>
      <odom_topic>/odom</odom_topic>
      <tf_topic>/tf</tf_topic>
      <frame_id>odom</frame_id>
      <child_frame_id>base_link</child_frame_id>
      <odom_publish_frequency>30</odom_publish_frequency>
    </plugin>
    <plugin filename="gz-sim-joint-state-publisher-system" name="gz::sim::systems::JointStatePublisher">
      <topic>/joint_states</topic>
    </plugin>
  </gazebo>
