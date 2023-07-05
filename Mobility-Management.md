In order to fully maximize the 300mmX200mm space given we combined motors and our chassis in the most optimal way possible

1. Obstacle Detection and Avoidance:
> * Continuously monitor the sensors to detect the color of the traffic signs.
> * If a green sign is detected, adjust the vehicle's position to keep to the left side of the lane.
> * If a red sign is detected, adjust the vehicle's position to keep to the right side of the lane.
> * If the last sign of the second round is reached, make the decision to continue in the same direction (green sign) or turn around (red sign).

2. Motors:
> * We used a one SG90 servo motor and one DC motor.
> * The servo motor was connected to a pivoting steering mechanism to allow the robot to turn
> * The DC motor was connected to the arduino via a shield to make the robot move forward or backward
> * The motor has a maximum speed of 10 mph
> * Each motor has their own wheels(i.e. servo turns 2 wheels that aren't being driven by the DC motor, and DC motor drives 2 wheels that don't turn

3. Turning mechanism:
> * We wanted very precise movements, so we used the servo motor in conjunction with a long bar to turn both front wheels at the same time
> * The front wheels turn about 90° at max.

4. Mounting parts:
> * We mounted all of our sensors with hot glue, as it is the most secure way to keep thing where they are without actually weakening the chassis.
> * Keep track of the vehicle's current position and orientation on the map.

5. Motor Control and Navigation:
> * Based on the planned path and the detected traffic signs, control the motors or actuators of the vehicle to navigate through the track.
> * Implement appropriate motor control algorithms to follow the planned path and adjust the position based on the detected signs.
> * Use feedback control mechanisms to ensure accurate navigation and adherence to the lane sides.

6. Iterative Process:
> * Continuously iterate through steps 4-6 to dynamically adjust the planned path, respond to the detected signs, and complete three laps while avoiding obstacles and following the lane sides.