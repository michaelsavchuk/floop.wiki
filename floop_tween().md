## floop_tween(ease, start, end, time, duration, opt1?, opt2?)

This script simply eases a value over a length of time. It is intended to be used internally, but it can be useful outside of floop for your own thing.

### Arguments
| Name     | Type |       Required      | Description                                                                                                                            |
|----------|------|:-------------------:|----------------------------------------------------------------------------------------------------------------------------------------|
| ease     | real |  :heavy_check_mark:️ | Easing equation to use. Refer to [here](https://github.com/Pixelrobin/floop-gms/wiki/Included-Enums) to view all the available values. |
| start    | real |  :heavy_check_mark:️ | The value to ease from                                                                                                                 |
| end      | real |  :heavy_check_mark:️ | The value to ease to                                                                                                                   |
| time     | real |  :heavy_check_mark:️ | The current time (in relation to duration)                                                                                             |
| duration | real |  :heavy_check_mark:️ | The total time the ease should take                                                                                                    |
| opt1?    | real |         :x:         | Extra argument 1 (for back eases, it's the overshoot) (for elastic eases, it's the amplitude)                                          |
| opt2?    | real |         :x:         | Extra argument 2 (for elastic eases, it's the period)                                                                                  |

### Returns
Real: The tweened value

### Usage example
This will ease the x position of an object from 0 to 100 using the quad_in equation over a duration of 3 seconds.
```gml
// --- CREATE EVENT --- //
time = 0;

// --- STEP EVENT --- //
var duration = game_get_speed(gamespeed_fps) * 3;

if time < duration {
    x = floop_tween(eases.quad_in, 0, 100, time, duration);
    time ++;
}
```