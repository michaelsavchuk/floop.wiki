## floop_group_create()
Create a floop group.

### Arguments
None

### Returns
Real: the floop group id (used for all the `floop_group_*` functions)

### Usage Example
Create a floop_group and set the "example" key to a random number.
```gml
var fg = floop_group_create();

floop_group_set(fg, "example", irandom(100));
```