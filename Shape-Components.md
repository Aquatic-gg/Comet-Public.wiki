Shape defines the offset from the origin for a particle. “emitter_shape_point” is currently the only offset component. This spawns particles at an offset. In this case, all the values are 0, so there is no offset. But here you could also use variables to change it. For example in explosion_projectile, you could have:
```json
"emitter_shape_point": {
     "offset": ["0.0", "emitter.age", "0.0"]
}
```
, which would make the particles spawn higher as the emitter got older.