## floop_group_set(id, key, value)
Sets the value of a given key in a floop group. If you pass the FLOOP_ALL macro as the key, it will set the value of all existing keys in the floop group.

## Arguments
|Name|Type|Required|Description|
|----|----|:------:|-----------|
|id|real|✔️|Id of floop group|
|key|string|✔️|The key to set or `FLOOP_ALL`|
|value|any|✔️|The value to set the key (or all) too|

## Returns
None

### Usage Example
Create a floop group and set the "example" key value to a random number.
```gml
var fg = floop_group_create();

floop_group_set(fg, "example", irandom(100));
```