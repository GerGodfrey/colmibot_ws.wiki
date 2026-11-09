for L in CLM_VL53L1XV2_2 CLM_VL53L1XV2_3 CLM_IMU_BMI270_1 CLM_LogitechC920Montaj_1__Logitech_C920Glass_1; do
  echo "===== $L ====="
  timeout 3 ros2 run tf2_ros tf2_echo base_link $L 2>/dev/null | grep -A9 "Translation" | head -10
done