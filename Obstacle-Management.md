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

4. Path Planning:
> * Define an algorithm to plan the optimal path for completing three laps based on the starting direction and the positions of the traffic signs.
> * Consider the rules for following the green and red signs and the decision based on the last sign of the second round.

5. Obstacle Detection and Avoidance:
> * Continuously monitor the sensors to detect the color of the traffic signs.
> * If a green sign is detected, adjust the vehicle's position to keep to the left side of the lane.
> * If a red sign is detected, adjust the vehicle's position to keep to the right side of the lane.
> * If the last sign of the second round is reached, make the decision to continue in the same direction (green sign) or turn around (red sign).

6. Motor Control and Navigation:
> * Based on the planned path and the detected traffic signs, control the motors or actuators of the vehicle to navigate through the track.
> * Implement appropriate motor control algorithms to follow the planned path and adjust the position based on the detected signs.
> * Use feedback control mechanisms to ensure accurate navigation and adherence to the lane sides.

7. Iterative Process:
> * Continuously iterate through steps 4-6 to dynamically adjust the planned path, respond to the detected signs, and complete three laps while avoiding obstacles and following the lane sides.


Using these steps, we were able to utlize our skills and put it into code: [WRO_pixyXarduino_circle_V1](https://github.com/tohanm06/LunarApex-Documentation/blob/main/src/WRO_pixyXarduino_circle_V1.ino)
