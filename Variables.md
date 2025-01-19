# Built-in Variables

You can use these in expressions with javascript in order to achieve complex behaviour. These are the main ones you might find yourself using:
- particle.age (in ticks)
- particle.maxLife (defined if you're using max_life for the particle lifetime)
- particle.pos.x(or .y or .z) (gets the position of the particle)

- emitter.age  (in ticks)

# User-defined Variables

You are now able to create your own variables and use them throughout your emitter via actions. These will be expanded on in the future heavily.
The contexts you have access to are particle_variable and emitter_variable. These can store variables that are defined dynamically, unlike just particle or emitter.
- randoms component
```json
"randoms": {
    "particle": 5,
    "emitter": 2
}
```
You can define how many randoms to create for either the particle or emitter context. This can then be used in expressions with particle_variable.random or emiter_variable.random. If you want to use more than one, add the number of the random after the variable (particle_variable.random4).