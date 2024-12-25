Main plugin folder is in /plugins/Comet/

Effects are defined as .json files inside, and can be spawned with /customparticle <name>, for example /customparticle fire_bright.

Models (not currently well supported) are defined in /Comet/models/ and each model must have its own folder; the name of the folder is how it'll be referenced in configurations. Check out the example "thingy" model as a reference.

In /Comet/textures are where you should place textures which you will use in particles. For simple textures, it must be a square image. If you want animation, you can have a wider texture. In this case, the texture's width must be a multiple of its height.
- For example, /Comet/textures/miserycat.png can be referenced in configuration with just "miserycat"
- /Comet/textures/ring is referenced with ring.0, ring.1, etc. since it has multiple variations defined inside. The sprite index starts at 0. Check out how the ring sprite is used in explosion_ring for a usage example.

Finally, the outputted resourcepack is in /Comet/output/. Currently this is generated on server restart; extremely soon, a command will be added to do this without restarting the server.

Try out /bloodparticle, /explosionparticle, and /fireparticle commands, as well as spawning the individual effects which are defined in /Comet (for example /customparticle explosion_ring).