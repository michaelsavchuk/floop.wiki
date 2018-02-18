## floop_group_get(id, key, default?)
Gets the value of a given key in a floop group. You can provide a default value to be returned in the case where the key doesn't exist.

### Arguments
| Name    | Type   |       Required      | Description                              |
|---------|--------|:-------------------:|------------------------------------------|
| id      | real   |  :heavy_check_mark:️ | Id of floop group                        |
| key     | string |  :heavy_check_mark:️ | The key to set or `FLOOP_ALL`            |
| default | any    |          :x:️        | Value to return if the key doesn't exist |

### Returns
The value stored in the given key.

### Usage Example
```gml
var fg = floop_group_create();

// Set "example" key for demonstration purposes
floop_group_set(fg, "example", 5);

foo = floop_group_get(fg, "example"); // foo should equal 5

// Notice that the "notset" key was never set.
baz = floop_group_get(fg, "notset"); // baz should equal undefined
bar = floop_group_get(fg, "notset", -1) // bar should equal -1
```

### Advanced
Since floop groups are made from ds_maps you can access them with the standard `ds_map` accessor syntax like so:
```
some_var = floop_group_id[? "key_name"]
```
> :warning: If you do that, make sure to never get or set the blank string value (`""`) unless you know what you are doing!
