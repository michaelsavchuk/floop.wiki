## floop_group_play(id, key, ease, start, end, delay, duration, loop?, opt1?, opt2?)
Queue a tween to ease a value under the given key in a floop group. For your convenience, the delay + duration is returned to make it easier to offset multiple tweens correctly. You can play a key as many times as you want, as this will not effect currently queued tweens on that key.

> :information_source: To actually update what you play, use `floop_group_update`.

> :information_source: Currently, the only way to stop this after playing is by using `floop_group_cancel`, **which cancels all tweens on a key**.

> :warning: Playing a value will not cancel any previous plays made that didn't finish yet. Take care to avoid overlap, as they can lead to unexpected behavior.

### Arguments
| Name     | Type   |       Required      | Description                                                                                                                                            |
|----------|--------|:-------------------:|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| id       | real   |  :heavy_check_mark:️ | Floop group id                                                                                                                                         |
| key      | string |  :heavy_check_mark:️ | Key to use                                                                                                                                             |
| ease     | real   |  :heavy_check_mark:️ | Easing equation to use. Refer to [here](https://github.com/Pixelrobin/floop-gms/wiki/Included-Enums) to view all the available values.                 |
| start    | real   |  :heavy_check_mark:️ | The value to ease from                                                                                                                                 |
| end      | real   |  :heavy_check_mark:️ | The value to ease to                                                                                                                                   |
| delay    | real   |  :heavy_check_mark:️ | Steps to delay before starting the tween                                                                                                               |
| duration | real   |  :heavy_check_mark: | The total time the tween should take                                                                                                                   |
| loop?    | real   |         :x:         | Looping mode. Defaults to `loops.none`. Refer to [here](https://github.com/Pixelrobin/floop-gms/wiki/Included-Enums) to view all the available values. |
| opt1?    | real   |         :x:         | Extra argument 1 (for back eases, it's the overshoot) (for elastic eases, it's the amplitude)                                                          |
| opt2?    | real   |         :x:         | Extra argument 2 (for elastic eases, it's the period)                                                                                                  |

### Returns
Real: the delay + duration (to help with proper offsetting)

### Usage Example
Create a floop group, and tween the "example" and "example2" key values over time one after another. "example2" will loop back and forth. Draw the values of "example" and "example2" on the screen for debug purposes.
```gml
// --- CREATE EVENT --- //
fg = floop_group_create();

// Tween "example" from 0 to 100 in 1000 frames after 300 frames from now
var next = floop_group_play(fg, "example", eases.expo_in, 0, 100, 300, 1000);

// Tween "example2" from 0 to 100, in 520 frames,
// looping back and forth via loops.patrol,
// and starting right after "example" is finished.
// (notice the use of the 'next' variable set previously for the delay argument)
floop_group_play(fg, "example2", eases.back_inout, 0, 100, next, 520, loops.patrol)

// --- STEP_EVENT --- //
floop_group_update(fg);

// --- DRAW GUI EVENT --- //
// Draw values for debug purposes
draw_text(4, 4, string(floop_group_get(fg, "example")));
draw_text(4, 16, string(floop_group_get(fg, "example2")));
```