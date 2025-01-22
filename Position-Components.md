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

- motion_position
```json
"motion_position": {
	"random_velocity": {
		"magnitude": "Math.random() * 0.3 + 0.5"
	},
	"acceleration": {
		"x": "0.0",
		"y": "-0.05",
		"z": "0.0"
	},
	"drag": "0.03",
	"restitution": "0.7",
	"on_collision": [
				{
			"command": "\"setblock ${Math.round(particle.pos.x)} ${Math.round(particle.pos.y)} ${Math.round(particle.pos.z)} stone\""
		}
	]
}
```

This component provides bounciness and physics. "acceleration" is evaluated every tick and is added onto the velocity of the particle. Drag is how much speed is lost every tick (0-1). Restitution is bounciness (0-1). "on_collision" is an event trigger. "random_velocity" or "initial_velocity" is the initial velocity. random velocity can have a magnitude, and optionally a bias and a spread:
```json
"random_velocity": {
	"magnitude": "Math.random() * 0.3 + 0.5",
	"bias": {
		"direction": {
			"x": 0,
			"y": 1,
			"z": 0
		},
	"spread": 0.2
	}
}
```

You can also just have:
```json
"initial_velocity": {
	"x": 0,
	"y": 1,
	"z": 0
}
```

Which simply gives that initial velocity.