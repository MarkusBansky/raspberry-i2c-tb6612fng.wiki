> A control class for the Grove - Motor Driver(TB6612FNG).

This class grants you all the same control over the driver board as would the official Grove Arduino library for this same module.

Include this class as follows:

```python
from raspberry_i2c_tb6612fng import MotorDriverTB6612FNG
```

To begin with, you need to create a new instance of this class, you can do it wherever you want to is convenient:

```python
driver = MotorDriverTB6612FNG()
```

This is it, this call to create an instance of this class would set up the I2C interface for the default address and set all required properties for you.

Now you are ready to use this driver for your needs.

## Methods

### standby()
This function put's your motors into the standby mode. Usually, you don't have to use this by yourself, unless you called `not_standby()` previously.

### not_standby()
Exit standby mode. Motor driver doesn't do any action at this mode.

### set_i2c_addr(addr: int)
Set the new address for this module.
- `addr` parameter must be an integer between (0x01~0x7f).

### dc_motor_run(chl: int, speed: int)
Output a specific amount of voltage to a specific motor. Voltage is between -255 and 255.
The negative voltage means the motor will go counterclockwise.

- `chl` parameter is the selection which motor to run. TB6612FNGMotors.MOTOR_CHA or TB6612FNGMotors.MOTOR_CHB.
- `speed` parameter is the speed at which to run this motor.

### dc_motor_break(chl: int)
Brake, stop the motor immediately.

- `chl` parameter is the selection which motor to break. TB6612FNGMotors.MOTOR_CHA or TB6612FNGMotors.MOTOR_CHB.

### dc_motor_stop(chl: int)
Stop the motor slowly.

- `chl` parameter is the selection which motor to stop. TB6612FNGMotors.MOTOR_CHA or TB6612FNGMotors.MOTOR_CHB.

### stepper_run(mode: int, steps: int, rpm: int)
Drive a stepper motor.

- `mode` parameter is a 4 driver mode: FULL_STEP, WAVE_DRIVE, HALF_STEP, MICRO_STEPPING, for more information: https://en.wikipedia.org/wiki/Stepper_motor#/media/File:Drive.png
- `steps` parameter is the number of steps to run, ranging from -32768 to 32767. When steps = 0, the stepper stops. When steps > 0, the stepper runs clockwise. When steps < 0, the stepper runs anticlockwise.
- `rpm` parameter is the revolutions per minute, the speed of a stepper, range from 1 to 300. Note that high rpm will lead to step loose, so rpm should not be larger than 150.

### stepper_stop()
Stop a stepper motor.

### stepper_keep_run(mode: int, rpm: int, is_cw: int)
Keep a stepper motor running. Keeps moving(direction same as the last move, default to clockwise).

- `mode` parameter is a 4 driver mode: FULL_STEP, WAVE_DRIVE, HALF_STEP, MICRO_STEPPING, for more information: https://en.wikipedia.org/wiki/Stepper_motor#/media/File:Drive.png
- `rpm` parameter is the revolutions per minute, the speed of a stepper, range from 1 to 300. Note that high rpm will lead to step loose, so rpm should not be larger than 150.
- `is_cw` parameter is used to set the running direction, true for clockwise and false for anti-clockwise.