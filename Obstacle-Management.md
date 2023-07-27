Our approach for the Obstacle Challenge was devised into steps:

1. Define the Obstacle Course:
> * The course consists of a track with randomly placed green and red traffic signs.
> * Green signs indicate keeping to the left side of the lane, and red signs indicate keeping to the right side.
> * The last sign of the second round determines whether to continue in the same direction (green sign) or turn around and complete the third round in the opposite direction (red sign).
> * The vehicle must complete three laps without moving or knocking down the traffic signs.
> * The starting direction (clockwise or counterclockwise) and the positions of traffic signs are randomly defined for each round.

2. Sensor Integration:
> * Determine the necessary sensors to detect the traffic signs (e.g., color sensors, computer vision).
> * Integrate and configure the sensors to detect and recognize the color of the signs.

3. Mapping the Course:
> * Create a map or representation of the track and the positions of the traffic signs.
> * Keep track of the vehicle's current position and orientation on the map.

4. Obstacle Detection and Avoidance:
> * Continuously monitor the sensors to detect the color of the traffic signs.
> * If a green sign is detected, adjust the vehicle's position to keep to the left side of the lane.
> * If a red sign is detected, adjust the vehicle's position to keep to the right side of the lane.
> * If the last sign of the second round is reached, make the decision to continue in the same direction (green sign) or turn around (red sign).

5. Motor Control and Navigation:
> * Based on the planned path and the detected traffic signs, control the motors or actuators of the vehicle to navigate through the track.
> * Implement appropriate motor control algorithms to follow the planned path and adjust the position based on the detected signs.
> * Use feedback control mechanisms to ensure accurate navigation and adherence to the lane sides.

6. Iterative Process:
> * Continuously iterate through steps 4-6 to dynamically adjust the planned path, respond to the detected signs, and complete three laps while avoiding obstacles and following the lane sides.

A simple flow diagram is shown below:

                       +----------------------------------+
                       |         Setup (once)             |
                       +----------------------------------+
                                |
                                v
+-----------------+     +-----------------+     +-----------------+
|   loop()        |---->|   deterorei()   |---->|    forward()    |
+-----------------+     +-----------------+     +-----------------+
                                |
                                v
                       +------------------+
                       |    anglec()      |
                       +------------------+
                                |
                                v
                          +----------+
                          | distance()|
                          +----------+
                                |
                                v
+-----------------+     +-----------------+     +-----------------+
|   if (clockwise) |---->|     while       |---->|   head.write()  |
+-----------------+     +-----------------+     +-----------------+
         |                          |
         v                          v
+-----------------+     +-----------------+
|    if (cor<12)   |     |   head.write()  |
+-----------------+     +-----------------+
         |                          |
         v                          v
     +--------+               +-------+
     | delay  |               |  break|
     +--------+               +-------+
The code begins in the setup() function, where various pins are initialized and the MPU6050 sensor is started.
The loop() function is executed continuously, and the robot starts moving forward with forward() function.
The robot's orientation is checked by calling anglec() to get the current angle using the MPU6050 sensor.
If clockwise is true, the robot turns right to scan for obstacles while keeping track of the number of turns with cor.
If distance(trigright, echoright) >= 100 (obstacle detected on the right), the robot keeps turning right until it reaches the desired angle, adjusting the head position using head.write().
Otherwise, the robot adjusts its head position based on the detected error and moves forward with forward().
If clockwise is false, the robot turns left to scan for obstacles while keeping track of the number of turns with cor.
If distance(trigleft, echoleft) >= 100 (obstacle detected on the left), the robot keeps turning left until it reaches the desired angle, adjusting the head position using head.write().
Otherwise, the robot adjusts its head position based on the detected error and moves forward with forward().
If cor is less than 12, the robot continues scanning for obstacles. Otherwise, it breaks out of the loop and stops moving.
Finally, the robot stops by setting both motor pins LOW.cv



Using these steps, we were able to utlize our skills and put it into code: [WRO_pixyXarduino_circle_V1](https://github.com/tohanm06/LunarApex-Documentation/blob/main/src/WRO_pixyXarduino_circle_V1.ino)
