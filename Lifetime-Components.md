## Particle
Particle Lifetime Components define when a particle is alive. Currently the only component is particle_lifetime_expression and has 2 usages:
```json
"particle_lifetime_expression": {
      "max_lifetime": "300.0"
    }
```

Every tick the particle checks whether its life is greater than the maximum lifetime and if so, it dies. Note that this supports javascript, and in the future will be evaluated only once per particle. For more complicated lifetimes, change "max_lifetime" to "expiration_expression". Then, if the expression is less than or equal to 0, the particle dies. For example:
```json
"particle_lifetime_expression": {
      "expiration_expression": "300.0 - particle.age"
    }
```

This is essentially identical to the first example, as particle will die after its age is 300 ticks.

## Emitter
For emitters, the only available component so far is "timed_emitter_lifetime" and only supports "expiration_expression" and can be used like:
```json
"timed_emitter_lifetime": {
      "expiration_expression": "emitter.age - 100.0"
    }
```