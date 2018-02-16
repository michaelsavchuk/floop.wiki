## floop_group_create()
Create a floop group.

> :information_source: To avoid memory leaks, make sure to destroy the floop group once you're done with it via [[floop_group_destroy|floop_group_destroy()]].

### Arguments
None

### Returns
Real: the floop group id (used for all the `floop_group_*` functions)

### Usage Example
Create a floop_group and update it every step.
```gml
// --- CREATE EVENT ---
var fg = floop_group_create();

// --- STEP EVENT ----
floop_group_set(fg, "example", irandom(100));
```