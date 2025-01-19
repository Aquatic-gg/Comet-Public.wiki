# Position Components
ALL OF THESE CAN (not necessarily should, however) BE STACKED! Each one adds onto the position of the previous one.
- initial_expression_position
```json
"initial_expression_position": {
     "x": "Math.random()",
     "y": "Math.random()",
     "z": 0
}
```
Replaces the shape expression component, and spawns particles at an initial offset relative to emitter.
- expression_position
```json
"expression_position": {
     "x": "Math.random()",
     "y": "Math.random()",
     "z": 0
}
```
Evaluated every tick and provides the specified offset.
- sphere_position
```json
"sphere_position": {
    "radius": 5
}
```
Provides an initial position offset with a uniform distribution within a sphere of the specified radius.
- attractor_position
```json
"attractor_position": {
    "type": "gravity_linear",
    "factor": 1,
    "attractors": [
        {
            "x": 0,
            "y": 0,
            "z": 0,
            "mass": "attractor_mass",
            "radius": 0.1
        }
    ],
    "on_hit_attractor": [
        "particle_die"
    ]
}
```
Creates attractors relative to emitter which attract the particle. type can be "gravity_linear" (decreases gravity linearly with distance), "gravity_squared" (decreases gravity with distance squared), and "flat" (doesn't decrease gravity over distance). Attractors have a mass (example is using a macro) which can be an expression. Radius defines the hitbox of the attractor. If a particle is in it, actions in the "on_hit_attractor" are triggered, in this case, just the particle's death.