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

In blood_splatter.json, in the motion position component you can also find:
```json
"on_collision": [
        {
          "emitter": "\"blood_decal\"",
          "offset": 0.1
        },
        "particle_die"
      ]
```

This is the beginnings of an action and events system. Here, it's specified that another emitter with the specified id will be spawned. Note that this emitter is spawned in the direction of the normal vector of the surface it hit. For example, if it hit the top of a block, the emitter will face up. The "offset" dictates the maximum amount of how far it will be moved in that direction. For blood_splatter, this means that it will spawn randomly from 0.0 to 0.1 blocks in whichever direction the object it hit was facing, prevenging z-fighting.

The second action is "particle_die" which just kills the current particle.