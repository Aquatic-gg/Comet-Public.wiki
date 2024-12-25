Components are how emitters are defined. For every emitter you must specify:
- A "display_type", which corresponds to the Billboard types (currently "center" and "fixed")
- Rate component

In explosion_projectile, “emitter_rate_steady” is currently the only type of rate component (more to be added). Here, in the “spawn_rate” you can define how many particles spawn PER SECOND. So if you put 40, 40 particles will spawn per second. But, in this file, it is not so simple. This will be easier to use in the future, but let's go over “"spawn_rate": "emitter.age == 1.0 ? 260.0 : 0.0"”.

First, emitter.age is one of the variable which expressions can access. emitter.age is IN TICKS how long the emitter has been alive.

This is a feature of javascript, where you can have an expression in the format (condition) ? (result, if true) : (result, if false). Here, the condition is “emitter.age == 1.0”, which means that when the emitter is 1 tick old, the “result, if true” will be used, which in this case, is 260 (remember that this is PER SECOND! So really this is 260/20 = 13 particles). If the emitter is not 1 tick old, it will not release any particles (0).

If you wanted more of a delay, you could change the “1.0” to be any other number, or if you wanted more particles spawned, just change the 260 to a higher number.

- Shape component
Shape defines the offset from the origin for a particle. “emitter_shape_point” is currently the only offset component. This spawns particles at an offset. In this case, all the values are 0, so there is no offset. But here you could also use variables to change it. For example in explosion_projectile, you could have:
```json
"emitter_shape_point": {
     "offset": ["0.0", "emitter.age", "0.0"]
}
```
, which would make the particles spawn higher as the emitter got older.

- Position component
The position component supports more complicated motion and should be preferred over the shape component. Currently, there are 2 available ones: motion_position_component and expression_position.

expression_position is the same as emitter_shape_point but with a slightly different format. These inconsistencies are planned to be fixed.
```json
"expression_position" {
     "x": "0.0",
     "y": "particle.age",
     "z": "0.0"
}
```

motion_position is much more complicated:
```json
"motion_position": {
      "random_velocity": {
        "magnitude": 0.03,
        "bias": {
          "direction": [
            0,
            1,
            0
          ],
          "spread": 0.5
        }
      },
      "acceleration": {
        "x": "(Math.random() - 0.5) * fire_spread",
        "y": "0.01 * Math.random() + 0.015",
        "z": "(Math.random() - 0.5) * fire_spread"
      },
      "drag": "0.2",
      "restitution": "0.5"
    }
```

the first part is the initial velocity, in this case called "random_velocity". Magnitude is how fast it is. Optionally, a direction and spread can be specified, with "direction" being a direction with x,y,z components. Spread is nonexistent at 0 and gets larger as the value is larger.

Next, the "acceleration" is the velocity which is added on to the velocity every tick. This, as you can see, also supports expressions.

Drag is how much of the velocity is lost every tick (1.0 is 100%, 0.0 is 0%). Make sure to set this to something above 0.0 so that the particles do not go flying off at potentially infinite speed (this might happen due to computer imprecision.)

Restitution is an optional variable. If not added, the particles will not collide with anything. If added, then they will collide with blocks that have collision boxes. Restitution is basically "bounciness", and goes from 0.0 to 1.0. Make sure to set this to some value above 0.0.

- Scale component
- Rotation component
- Particle lifetime component
- Sprite component
- Emitter lifetime component

Many of these are inspired from Snowstorm. Currently there are no default values for components, and you must specify something for all of them.

Check out any of the examples files for the format.