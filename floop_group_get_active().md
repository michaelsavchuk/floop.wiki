## floop_group_get_active(id)
Get all of the currently "active" keys in the floop group (meaning they are currently being tweened).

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
	floop_group_play(fg, "example", eases.expo_in, 0, 100, 300, 1000);
}

show_debug_message(floop_group_get_active(fg)); // Should return [0, 1, 2, 3, 4]
```