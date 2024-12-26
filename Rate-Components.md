In explosion_projectile, “emitter_rate_steady” is currently the only type of rate component (more to be added). Here, in the “spawn_rate” you can define how many particles spawn PER SECOND. So if you put 40, 40 particles will spawn per second. But, in this file, it is not so simple. This will be easier to use in the future, but let's go over “"spawn_rate": "emitter.age == 1.0 ? 260.0 : 0.0"”.

First, emitter.age is one of the variable which expressions can access. emitter.age is IN TICKS how long the emitter has been alive.

This is a feature of javascript, where you can have an expression in the format (condition) ? (result, if true) : (result, if false). Here, the condition is “emitter.age == 1.0”, which means that when the emitter is 1 tick old, the “result, if true” will be used, which in this case, is 260 (remember that this is PER SECOND! So really this is 260/20 = 13 particles). If the emitter is not 1 tick old, it will not release any particles (0).

If you wanted more of a delay, you could change the “1.0” to be any other number, or if you wanted more particles spawned, just change the 260 to a higher number.