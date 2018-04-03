Welcome to the Data-Recording wiki!
As an introduction to ADAS and Autonomous systems, a preliminary setup was done with basic sensors such as:
1.	L1 GNSS (Mobile)
2.	IMU (Honeywell HG1120)

Inference:
IMU:
1.	We can infer the vehicle to road motion calculations which offers the vehicle dynamics. 
GNSS:
1.	The GNSS data accuracy was good but due to lack of differential correction, the location data was offset.
2.	A steady state output can be achieved by fusing the location data with the IMU data.
