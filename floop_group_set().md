## floop_group_set(id, key, value)
Sets the value of a given key in a floop group. If the key doesn't exist, it is created for you. If you pass the FLOOP_ALL macro as the key, it will set the value of all existing keys in the floop group.

> :information_source: If the key value is currently being tweened by the group, it will be overwritten the next time you update.

> :warning: Using `FLOOP_ALL` to set all keys can be potentially slow, so be careful!

### Arguments
| Name  | Type   |       Required      | Description                           |
|-------|--------|:-------------------:|---------------------------------------|
| id    | real   |  :heavy_check_mark:️ | Id of floop group                     |
| key   | string |  :heavy_check_mark:️ | The key to set or `FLOOP_ALL`         |
| value | any    |  :heavy_check_mark:️ | The value to set the key (or all) too |

### Returns
None

### Usage Example
Create a floop group and set the "example" key value to a random number.
```gml
var fg = floop_group_create();

floop_group_set(fg, "example", irandom(100));
```