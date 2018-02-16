## Tweening values
If you simply want to tween a single value like many other libraries out there, use [[floop_tween|floop_tween()]].

## Using Floop Groups
Floop groups are built off of `ds_maps`, once created, you can access them as such but it's best not to unless you know what you are doing. If you do, make sure to never set or get an empty string as the key since it is used internally to make floop groups work.

The basic idea is that you can set and get values by their keys like a normal `ds_map`, with the added bonus of being able to queue tweens on certain key values in a fire-and-forget way.

### Creating a floop group
Simple enough, use [[floop_group_create|floop_group_create()]]. Store the returned id so you can refer to it later, just like many other things in gamemaker.
```gml
fg = floop_group_create();
```

### Getting and setting values
Use [[floop_group_set|floop_group_set()]] and [[floop_group_get|floop_group_get()]] to get and set values of keys in the floop group.
```gml
fg = floop_group_create();

// Set the "hi" value to 0
floop_group_set(fg, "hi", 0);

// Set all the keys in the floop group to 0
floop_group_set(fg, FLOOP_ALL, 0)

// Get the "hi" value in a floop group
var foo = floop_group_get(fg, "hi")

// Since floop groups use ds_maps, you can also access values using accessors
var foo = fg[? "hi"]
```

### Tweening values
To tween values in a floop group, use [[floop_group_play|floop_group_play()]] and [[floop_group_update|floop_group_update()]]. You can play tweens on keys as many times as you want, but be careful that your tweens do not overlap, as there are no checks for that at the moment and it could lead to unexpected behavior.

This will overwrite the appropriate keys in the floop group, so if you set a key value via [[floop_group_set|floop_group_set()]], it will be overwritten if there is a tween playing on it the next time you run `floop_group_update`.
```gml
// --- CREATE EVENT --- //
fg = floop_group_create();

// Tween "example" from 0 to 100 in 1000 frames after 300 frames from now
var next = floop_group_play(fg, "example", eases.expo_in, 0, 100, 300, 1000);

// Then tween "example" from 100 to 200, in 520 frames,
// looping back and forth via loops.patrol,
// and starting right after "example" is finished.
// (notice the use of the 'next' variable set previously for the delay argument)
floop_group_play(fg, "example", eases.back_inout, 0, 100, next, 520, loops.patrol)

// --- STEP_EVENT --- //
floop_group_update(fg); // Update everything and progress the tweens
```

### Canceling tweens
Use [[floop_group_cancel|floop_group_cancel()]]. Useful if you change your mind or want to stop a loop. Please note that you can only cancel all of the tweens on a key at once.

### Cleaning up after yourself
Destroy a floop group via [[floop_group_destroy|floop_group_destroy()]] once you're done with it to avoid memory leaks.
```
floop_group_destroy(fg);
```