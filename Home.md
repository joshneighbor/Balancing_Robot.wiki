Welcome to the Balancing_Robot wiki!
Project for Signals and Systems course

September 2015 - December 2016

This project involves assembling a single-board processor, servo driven, mobile inverted pendulum (MiP).
 
For this project: I derived a set of equations which govern the MiP’s motion, I then developed a real-time feedback controller model to balance the robot, and implemented the controller in software. This project also furthered my understanding of micro-controllers, actuators, and communication processors such as UART, SPI and I2C. 
 
Starting with the equations of motion for the MiP I developed a model G1(s) as a transfer function from normalized duty cycle of the motors to angle Theta of the MiP. From this I design a stabilizing transfer function D1(s) to keep the MiP upright.
 
I then designed a second controller, D2, to stabilize the wheel position, Phi. Since the dynamics of Theta and Phi are very different, I was able to stabilize them by using a successive loop closure method. With the entire successive loop closure system modeled in MATLAB I was able to adjust the controllers until I had a system I felt would work. I plotted the step response to check my work.
 
With a working the model the next step was to implement it in software. The MIP use the BeagleBone Black (from Texas Instruments) which runs the Linux kernel. The software was implemented in C, using an open source robotics library written by James Strawson. 
 
The first step involved making the angle estimate more accurate I accomplished this by creating a complementary filter angle estimator using the X-axis Gyro measurement along with the accelerometer estimate. Using a low pass filter on the accelerometer-derived angle data and a high pass filter on the gyroscope-derived angle estimate, and tinkering with the rise time for a sensor sample rate of 50hz, I was able to get a more accurate angle estimate. I then used  Tustin’s approximation in order to get functions in discrete time I could implement in my program.
 
The next step involved taking my continuous time controllers, from above, which I had developed in MATLAB, discretizing them and implementing those equations into my software. I also updated my complementary filter code to include an estimate of angle Phi by averaging the encoder readings for each wheel position. 
 
Next I implemented my difference equation for D1, this was all done inside the IMU interrupt function at 200Hz. I then created a separate thread which implements the outer loop difference equation for D2. Finally, several iterations of testing and tweaking were needed. 

In addition I did a lot of work to look at this problem in state-space as well