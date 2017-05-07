# **FFB Types**

The FFB types are divided into 2 main categories; those that are based on the iRacing telemetry output and those that are based on the normal, DirectInput FFB output ('DIRECT' modes). iRacing updates the telemetry near the end of each iteration of it's main loop (which is run 60 times per second) and the modes that are based on telemetry therefore have a minimum latency of ~ 15 ms. The minimum latency of the DIRECT modes is the same as the normal iRacing FFB. Where approximate latencies are listed, they are referenced to the normal iRacing FFB.

* 60 Hz - SteeringWheelTorque telemetry data written out immediately to your wheel. Input rate: 60 Hz / Output rate: 60 Hz. Total extra latency ~ telemetry latency (15 ms).

* 120 Hz - SteeringWheelTorque_ST telemetry data fed at 120 Hz - we only use 2 samples of the available 6 and throw the rest away. Input rate: 6 x 60 Hz / Output rate: 120 Hz. Total extra latency ~ telemetry latency + 8 ms (23 ms).

* 360 Hz - SteeringWheelTorque_ST telemetry data written out with a necessary delay to space the samples out in time. Input rate: 6 x 60 Hz / Output rate: 360 Hz. Total extra latency ~ telemetry latency + 14 ms (29 ms).

* 60 Hz interpolated - the 60 Hz SteeringWheelTorque data with an extra 14ms delay that we fill in with a cosine interpolation between the last sample and the current one. Input rate: 60 Hz / Output rate: 360 Hz. Total extra latency ~ telemetry latency + 14 ms (29 ms).

* 360 Hz interpolated - SteeringWheelTorque_ST telemetry data with linear interpolation between samples to give 720 Hz output. Input rate: 6 x 60 Hz / Output rate: 720 Hz. Total extra latency ~ Fixed latency + 14 ms (29 ms)

* 60 Hz direct - iRacing FFB direct. Input rate: 60 Hz / Output rate: 60 Hz. Controlled by iRacing settings. Total extra latency ~ 0 (0 ms)

* 60 Hz direct interpolated - iRacing FFB direct with cosine interpolation. Controlled by iRacing settings. Input rate: 60 Hz / Output rate: 360 Hz. Total extra latency ~ 14 ms (14 ms)

* 60 Hz direct filtered - iRacing FFB direct, upsampled and passed through a low-latency digital FIR filter. Controlled by iRacing settings. Input rate: 60 Hz / Output rate: 360 Hz. Total extra latency ~ a few ms (a few ms)
