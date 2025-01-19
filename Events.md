# Events
You can trigger certain actions on events. note that emitter events only have access to emitter context, so some actions cannot be used in them (such as killing a particle). the full list of events right now is:
- on_collision in motion_position
- on_hit_attractor in attractor_position
- on_emitter_init, on_emitter_death, on_emitter_tick, on_particle_init, on_particle_death, on_particle_tick

all of these generic ones are in the format:
```json
"<component name here>": []
```
- on_emitter_timeline, on_particle_timeline
```json
"on_<emitter or particle>_timeline": {
    "5": [],
    "7": []
}
```
Inside the parenthesis, you are able to put actions.