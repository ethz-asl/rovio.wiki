## Build Configuration

## Camera Intrinsics
The camera intrinsics have to be provided by a yaml-file for each employed camera. The path of the yaml-file can be set in _rovio.info_ (Camera0 - CalibrationFile) or alternatively be loaded through rosparam (e.g. \<param name="camera0_config" value="$(find rovio)/cfg/euroc_cam0.yaml"/\>). There is an example yaml-file in the _/cfg_ folder.

See https://github.com/ethz-asl/kalibr for a possible calibration tool.

## Camera Extrinsics
The IMU-camera extrinsics are calibrated online (recommended). However reasonable initial guesses have to be provided in order for ROVIO to converge and not to drift away. Also, if your initial guesses is not very accurate be sure to sufficiently excite the sensor setup (especially rotational motion).

The initial guess can be set in the _rovio.info_ file. You have to provide qCM (quaternion representing the rotation from IMU to camera in JPL-convention) and MrMC (position of camera w.r.t. the IMU coordinate frame). MrMC is often not very critical and a (0,0,0) initial guess is often good enough. qCM is more critical as it can strongly vary between sensor setups. If you do not know the relative orientation between your IMU and camera you can try the different 90 degrees rotation that exists in 3D (e.g. (0,0,0,1), (0.707,0,0,0.707), (1,0,0,0), (-0.707,0,0,0.707), ..., there are 24 different possibilities). One initial guess should end up in a stable estimation and you can read the calibrated qCM and MrMC by enabling the verbose in _rovio.info_.

## Noise Parameters

## Other Parameters