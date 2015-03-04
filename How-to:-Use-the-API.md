Unlike with our previous sub Gilligan, Poseidon organizes the software so that the high-level control code doesn't have to worry about low-level subtleties. Developers in Ruby don't have to worry about drivers, motor controls, or whether the communication protocols are initialized. It's all abstracted away. Therefore, Ruby developers have straightforward and easy methods at their disposal. These are:

## Stable Calls
These methods are generally bug-free and should work as expected.
### Thrust Controller

| Ruby Code | Arguments | Function | Notes |
| --- | --- | ---- | --- |
| thrust = ThrustController.new | None | Constructor, creates ThrustController object, initializes the PWM drivers that control the motors. | Attempts to create two ThrustControllers results in an error. |
| thrust.setForwardThrust | Float in [-1, 1] range | Sets the large forward thrusts to the given power. | Be aware that full power is very fast. |
| thrust.setPanThrust | Float in [-1, 1] range | Sets the left/right thrusters to the given power. | Positive value will drift to the right. |
| thrust.setDiveThrust | Float in [-1, 1] range | Sets the vertical thrusters to the given power. | Positive value will submerge the sub. |
| thrust.setYawThrust | Float in [-1, 1] range | Powers the left/right thrusters in opposite directions to turn the sub on its plane. | Positive argument is clockwise. |
| thrust.accelerateForward | Float in [-1, 1] range, integer in [1, &infin;] range | Linearly accelerates the forward thrusters from 0 to the given thrust, in the given amount of seconds. | Second argument is optional, defaults to 2. |
| thrust.acceleratePan | Float in [-1, 1] range, integer in [1, &infin;] range | Linearly accelerates the left/right thrusters from 0 to the given thrust, in the given amount of seconds. | Second argument is optional, defaults to 2. |
| thrust.accelerateDive | Float in [-1, 1] range, integer in [1, &infin;] range | Linearly accelerates the vertical thrusters from 0 to the given thrust, in the given amount of seconds. | Second argument is optional, defaults to 2. |
| thrust.accelerateYaw | Float in [-1, 1] range, integer in [1, &infin;] range | Linearly accelerates yaw rotation, in the given amount of seconds. | Second argument is optional, defaults to 2. |

## Experimental Calls
These methods are new and are under development. Use with caution.

## Upcoming Calls
These methods are planned but are not in the API yet.