# vrlib sensor flow
```
DeviceManager-onEvent->HIDDevice  XXXDevice--onInputReport-->SensorDeviceImpl-->SensorFusion
```
# sensor fusion
sensor fusion can reduce the tracking latency to about 1 ms.

# sensor predict

```
// This is a "perceptually tuned predictive filter", which means that it is optimized
// for improvements in the VR experience, rather than pure error.  In particular,
// jitter is more perceptible at lower speeds whereas latency is more perceptable
// after a high-speed motion.  Therefore, the prediction interval is dynamically
// adjusted based on speed.  Significant more research is needed to further improve
// this family of filters.
Posef calcPredictedPose(const PoseStatef& poseState, float predictionDt) {
		pose.Orientation = pose.Orientation
				* Quatf(angularVelocity, angularSpeed * dynamicDt);
}
```

# sensor correction

```
void SensorFusion::handleMessage(const MessageBodyFrame& msg) {
	// Tilt correction based on accelerometer
	if (EnableGravity)
		applyTiltCorrection(DeltaT);
	// Yaw correction based on magnetometer
	if (EnableYawCorrection && HasMagCalibration())
		applyMagYawCorrection(mag, magBias, gyro, DeltaT);

	// Store the lockless state.
	StateForPrediction state;
	state.State = State;
	state.Temperature = msg.Temperature;
//	RecenterMutex.DoLock();
	UpdatedState.SetState(state); 	
```