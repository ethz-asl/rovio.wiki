# Build Configuration

# Camera Intrinsics
The camera intrinsics have to be provided by a yaml-file for each camera. The path of the yaml-file can be set in rovio.info (Camera0 - CalibrationFile) or alternatively be loaded through rosparam (e.g. \<param name="camera0_config" value="$(find rovio)/cfg/euroc_cam0.yaml"/\>). There is an example yaml-file in the /cfg folder.

# Camera Extrinsics

# Noise Parameters