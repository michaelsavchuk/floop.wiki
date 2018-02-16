## floop_group_cancel(id, key, wait?)
Cancels all tweens associated with a given key or all keys if `FLOOP_ALL` is used. Optionally, you can wait for the currently playing tweens to finish before canceling them (useful for stopping loops) by passing true as a third argument.

### Arguments
| Name  | Type    |       Required      | Description                                                   |
|-------|---------|:-------------------:|---------------------------------------------------------------|
| id    | real    |  :heavy_check_mark:️ | Id of floop group                                             |
| key   | string  |  :heavy_check_mark: | The key to cancel tweens for                                  |
| wait? | boolean |         :x:         | Whether to wait for currently playing tweens before canceling |

### Returns
None

### Usage Example
Create a floop group and play the "example" key with a loop except (SIKE!) you actually cancel it once it finishes.
```gml
var fg = floop_group_create();

floop_group_play(fg, "example", eases.expo_in, 0, 100, 300, 1000, loops.replay);
floop_group_cancel(fg, "example", true);
```
