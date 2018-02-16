These enums are used in [[floop_tween|floop_tween()]] and [[floop_group_play|floop_group_play()]] to make specifying what you want easier.

## `eases`
Used to specify an easing equation, which is the way that the value will be interpreted. For some nice visuals into what each easing equation does, look at [easings.net](http://easings.net/)

```gml
enum eases {
	sudden,        // 0
	
	linear,        // 1
	
	sine_in,       // 2
	sine_out,      // 3
	sine_inout,    // 4
	
	quad_in,       // 5
	quad_out,      // 6
	quad_inout,    // 7
	
	cube_in,       // 8
	cube_out,      // 9
	cube_inout,    // 10
	
	quart_in,      // 11
	quart_out,     // 12
	quart_inout,   // 13
	
	quint_in,      // 14
	quint_out,     // 15
	quint_inout,   // 16
	
	expo_in,       // 17
	expo_out,      // 18
	expo_inout,    // 19
	
	circ_in,       // 20
	circ_out,      // 21
	circ_inout,    // 22
	
	back_in,       // 23
	back_out,      // 24
	back_inout,    // 25
	
	elastic_in,    // 26
	elastic_out,   // 27
	elastic_inout, // 28
	
	bounce_in,     // 29
	bounce_out,    // 30
	bounce_inout   // 31
}
```

## `loops`
These are used to specify a looping style for your tweens. Only be used in [[floop_group_play|floop_group_play]].

```
enum loops {
	none,   // No looping
	replay, // Replay over and over, restarting every time
	patrol  // Replay back and forth, switching the start and end every time
}
```