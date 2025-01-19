# Actions

actions can either be emitter actions or particle actions. the difference should be understandable from reading through the list. emitter actions can be called from a particle event but particle actions cannot be called from an emitter event. they can either be just some text or a json object. for example:
```json
"some_actions": [
    "emitter_die",
    {
        "command": "\"kill @e\""
    }
]
```
- emitter_die (emitter action)

kills the emitter.
- particle_die (particle action)

kills the particle.
spawning sub emitters (this replaces the bundle and subemitter components from before) (emitter or particle action)
```json
{
    "emitter" : "explosion_smoke",
    "space": "parent_particle"
}
```
"emitter" simply states which emitter to spawn by id.

"space" is how the emitter will be located. it can be "parent_particle" (moves with the particle that spawned it), "parent_emitter" (moves with the emitter that spawned it), or "world" (no association).

note that if you do this in the on_particle_init component and have the space as "parent_particle", you can spawn emitters as sub-emitters! if you do it in on_emitter_init and have the space as "world" or "parent_emitter", this is the same thing as the bundled component!

running commands (particle action)
```json
{
    "command": "\"kill @e\""
}
```
Runs a command from console. Note that you NEED " around the command.
javascript expressions (emitter OR particle action)
```json
{
    "expressions": [
        "\"particle_variable.x = 5\""
    ]
}
```
Allows you to edit or add to variables in either the particle or emitter object. Here for example, the variables for the particle "x" is set (or created) to 5. Now, all other expressions can use this variable. Here is another example spawning a zombie at the particle's location:
```json
{
    "command": "\"summon zombie ${particle.pos.x} ${particle.pos.y} ${particle.pos.z}\""
}
```