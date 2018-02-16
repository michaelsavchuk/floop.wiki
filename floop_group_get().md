## floop_group_get(id, key, default?)
Gets the value of a given key in a floop group. You can provide a default value to be returned in the case where the key doesn't exist.

### Arguments
| Name  | Type   |       Required      | Description                           |
|-------|--------|:-------------------:|---------------------------------------|
| id    | real   |  :heavy_check_mark:️ | Id of floop group                     |
| key   | string |  :heavy_check_mark:️ | The key to set or `FLOOP_ALL`         |
| value | any    |  :heavy_check_mark:️ | The value to set the key (or all) too |

### Returns
The value stored in the given key.

### Usage Example
Create a floop group and set the "example" key value to a random number.
```gml
var fg = floop_group_create();

floop_group_set(fg, "example", irandom(100));
```

### Advanced use
Since floop groups are made from ds_maps you can access them with the standard `ds_map` accessor syntax like so:
```
some_var = floop_group_id[? "key_name"]
```
> :warning: If you do that, make sure to never get or set the blank string value (`""`) unless you know what you are doing!
