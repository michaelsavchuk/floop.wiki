## Tweening values
If you simply want to tween a value, use [`floop_tween`](floop_tween()). A good reference for tweening is can be found [here](http://easings.net).

Let's say we want to change the x and y scale of an object from 1 to 2 over 1000 frames...
```gml
// --- CREATE EVENT ---
time = 0;
total_duration = 50;
scale = 1;

// --- STEP EVENT ---
if time < total_duration {
	// Set scale to the a tweened value from 1 to 2, based on the time
	scale = floop_tween(eases.back_inout, 1, 2, time, total_duration);

	time ++;
}

// --- DRAW EVENT ---
// Draw a sprite using the scale
draw_sprite_ext(sprite_index, image_index, x, y, scale, scale, 0, c_white, 1);
```

And that should look something like this:

![Animation demonstrating a sprite tweening it's image scale.](images/getting-started-tween.gif)

See? Easy! However, what if we need something a little bit more fancy like this:

![Animation demonstrating a sprite tweening it's image scale.](images/getting-started-tween-2.gif)

The code gets really complicated fast...
```gml
// --- CREATE EVENT ---
scale = 1;
scale_time = 0;
scale_duration = 20;

y_offset = room_height;
y_offset_time = 0;
y_offset_duration = 30;

rotation = 0;
rotation_time = 0;
rotation_duration = 50;

// --- STEP EVENT ---
if y_offset_time < y_offset_duration {
	y_offset = floop_tween(
		eases.back_out, room_height, room_height / 2,
		y_offset_time, y_offset_duration
	);
	
	y_offset_time ++;
}

if y_offset_time > y_offset_duration / 2 {
	if scale_time < scale_duration {
		scale = floop_tween(eases.quint_out, 1, 2, scale_time, scale_duration);
		scale_time ++;
	} else {
		if rotation_time < rotation_duration {
			rotation = floop_tween(eases.bounce_out, 0, 360, rotation_time, rotation_duration);
			rotation_time ++;
		}
	}
}

// --- DRAW EVENT ---
// Draw a sprite using the scale
draw_sprite_ext(sprite_index, image_index, x, y_offset, scale, scale, rotation, c_white, 1);
```

Ok, maybe that's not too bad, but it's difficult to maintain and track and there are extra object variables everywhere. Wouldn't it be nice if there was a different way of doing something like that?

That's when floop groups come in! They make everything easier. If you used floop groups to achieve the above effect, the code would look like this:
```gml
// --- CREATE EVENT ---
fg = floop_group_create();

// Set up all the tweens
var offset = floop_group_play(fg, "y_offset", eases.back_out, room_height, room_height / 2, 0, 30);
offset = floop_group_play(fg, "scale", eases.quint_out, 1, 2, offset / 2, 20);
floop_group_play(fg, "rotation", eases.bounce_out, 0, 360, offset, 50);

// --- STEP EVENT ---
floop_group_update(fg);

// --- DRAW EVENT ---
draw_sprite_ext(
	sprite_index, image_index, x,
	floop_group_get(fg, "y_offset"),
	floop_group_get(fg, "scale"),
	floop_group_get(fg, "scale"),
	floop_group_get(fg, "rotation"),
	c_red, 1
);
```
Much better, but a little confusing to look at at first, here is how to work with floop groups...

## Using Floop Groups
The point of floop groups is to make it easier to manage your tweens. Under the hood, they are just Gamemaker Studio's `ds_map`, with a few extra additions. If you don't know what a `ds_map` is, I suggest you [look into them](https://docs.yoyogames.com/source/dadiospice/002_reference/data%20structures/ds%20maps/index.html) before using floop groups. You can get or set values in the floop group by using *keys*, and you can tell the group to tween the value of a key however you want. Keys can be anything you want; strings, numbers and even arrays. Using a blank string (`""`) as a key in places will return errors though, as that key is used internally.

### Creating a floop group
Simple enough, use [`floop_group_create`](floop_group_create()). Store the returned id so you can refer to it later, just like `ds_maps` and many other things in gms.
```gml
fg = floop_group_create();
```

### Getting and setting values
Use [`floop_group_get`](floop_group_get()) and [`floop_group_set`](floop_group_set()) to get and set values of keys in the floop group.
```gml
fg = floop_group_create();

// Set the "hi" value to 0
floop_group_set(fg, "hi", 0);

// Set all the keys in the floop group to 0
floop_group_set(fg, FLOOP_ALL, 0)

// Get the "hi" value in a floop group
var foo = floop_group_get(fg, "hi")

// Since floop groups use ds_maps, you can also access values using ds_map accessors
// However, this doesn't give you the protections provided by the scripts...
var foo = fg[? "hi"]
```

### Tweening values
To tween values in a floop group, use [`loop_group_play`](floop_group_play()) and [`floop_group_update`](floop_group_update()). You can play tweens on keys as many times as you want, but be careful that your tweens do not overlap, as there are no checks for that at the moment and it could lead to unexpected behavior.

This will overwrite the appropriate keys in the floop group, so if you set a key value via [`floop_group_set`](floop_group_set()), it will be overwritten if there is a tween playing on it the next time you run [`floop_group_update`](floop_group_update()).

Optionally, you can set your tween to loop if you want, by passing an optional argument.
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
Use [`floop_group_cancel`](floop_group_cancel()). Useful if you change your mind or want to stop a loop. Please note that you can only cancel all of the tweens on a key at once.

### Cleaning up after yourself
Destroy a floop group via [`floop_group_destroy`](floop_group_destroy()) once you're done with it to avoid memory leaks.
```
floop_group_destroy(fg);
```