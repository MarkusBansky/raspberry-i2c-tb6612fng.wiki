This library contains additional easing functions that can be used for [MotorDriverTB6612FNG_Easy](MotorDriverTB6612FNG_Easy).

Functions are imported like the following:

```python
from raspberry_i2c_tb6612fng.easings import tb6612fng_easy_fn_in_quad
```

## Functions
Here is just the list of functions available, it should be obvious what those functions are and how they are calculated.

### tb6612fng_easy_fn_in_expo
### tb6612fng_easy_fn_out_expo
### tb6612fng_easy_fn_in_quad
### tb6612fng_easy_fn_out_quad
### tb6612fng_easy_fn_in_cubic
### tb6612fng_easy_fn_out_cubic

You can also create your own easing function. It must take a single float parameter as input, this parameter is always between 0 and 1. On output, this function must return a float between 0 and 1 as well.

Here is an example implementation:

```python
def tb6612fng_easy_fn_out_cubic(t):
    """
    Cubic out easing function.
    :param t: Time from 0 to 1 where 1 is the end of transition.
    :return: A X value for this transition from 0 to 1.
    """
    return 1 - math.pow(1 - t, 3)
```

Then you can pass your function name as an argument instead of the built-in ones.