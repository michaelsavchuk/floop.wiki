## floop_group_update(id, delta?)
Updates all the tweens set with [[floop_group_play|floop_group_play()]] in a floop_group. this will write to the appropriate keys in the floop group, overwriting any manual edits. You can supply a delta value, which is what the time in the tweens will increment by, though it must be positive. If it's zero, the script simple gets stopped early.

### Arguments
| Name   | Type |       Required      | Description                                   |
|--------|------|:-------------------:|-----------------------------------------------|
| id     | real |  :heavy_check_mark:️ | Id of floop group                             |
| delta? | real |         :x:         | Amount to progress time by (must be positive) |

### Returns
None

### Usage Example
Create a floop group and set the "example" key value to a random number.
```gml
var fg = floop_group_create();

floop_group_set(fg, "example", irandom(100));
```
