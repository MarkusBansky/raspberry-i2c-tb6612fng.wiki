> A control class inherited from for the Grove - Motor Driver(TB6612FNG) main class MotorDriverTB6612FNG.

This class grants you the same control over the driver board as would the official Grove Arduino library for this same module **and** it extends two more methods for smooth motor control and one method to change easing function.

> **Attention!**
> This class shares the same functionality with **MotorDriverTB6612FNG** class as it inherits that class.
> If you would like to read all basic functionality, please go to the [page with MotorDriverTB6612FNG docs](MotorDriverTB6612FNG).
> This page would only contain the extended functionality documentation.

Include this class as follows:

```python
from raspberry_i2c_tb6612fng.easings import MotorDriverTB6612FNG_Easy
```

You would also like to include any of the easing functions as well:

```python
from raspberry_i2c_tb6612fng.easings import MotorDriverTB6612FNG_Easy, tb6612fng_easy_fn_in_quad
```

Now you should set the easing function at least once before trying to call smiith motor run, and you can change the smoothing function every time before controlling your DC motors.

```python
driver.set_easing_fn(tb6612fng_easy_fn_in_quad)
```

Now you are ready to go!

## Methods

### set_easing_fn(fn)
This function changes the easing function for this easing motor class.

### dc_motor_run_e(chl: int, speed_from: int, speed_to: int, transition_time: float, transition_step: float)
This function operates only a single motor at once.
If you want to easily move two motors simultaneously, use the function 'dc_motors_run_e'.
This function creates a smooth transition from starting speed to target in a specific amount of seconds.


- `chl` parameter is the selection which motor to run. MOTOR_CHA or MOTOR_CHB.
- `speed_from` parameter is the starting speed of the motor to make the transition from.
- `speed_to` parameter is the target speed of the motor.
- `transition_time` (def: 3.0) parameter is the time to make this transition in seconds. (max 5 sec). Default: 3sec.
- `transition_step` (def: 0.1) parameter is the time increase step. (max 0.25sec) Default: 100 ms.

### dc_motors_run_e(speed_from: int, speed_to: int, transition_time: float, transition_step: float)
This function operates both motors at once. 
This function creates a smooth transition from starting speed to target in a specific amount of seconds.

- `speed_from` parameter is the starting speed of the motor to make the transition from.
- `speed_to` parameter is the target speed of the motor.
- `transition_time` (def: 3.0) parameter is the time to make this transition in seconds. (max 5 sec). Default: 3sec.
- `transition_step` (def: 0.1) parameter is the time increase step. (max 0.25sec) Default: 100 ms.
