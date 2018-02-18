## floop_group_get_active(id)
Keys that are currently being tweened are considered "active". This will get all of the currently active keys in the floop group. Remember that keys can be almost anything, not just strings.

### Arguments
| Name | Type |       Required      | Description    |
|------|------|:-------------------:|----------------|
| id   | real |  :heavy_check_mark:️ | Floop group id |

### Returns
Array\<any>: an array of all the active keys.

### Usage Example
Create a floop_group, play some tweens and then get all the active ones.
```gml
var fg = floop_group_create();

for (var t = 0; t < 5; t +++) {
	// Play tweens with incremental real keys
	floop_group_play(fg, t, eases.expo_in, 0, 100, 300, 1000);
}

// Play a tween with a string key for fun
floop_group_play(fg, "hi", eases.expo_in, 0, 100, 300, 1000);

show_debug_message(floop_group_get_active(fg)); // Should return [0, 1, 2, 3, 4, "hi"]
```