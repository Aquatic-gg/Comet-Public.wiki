Main plugin folder is in /plugins/Comet/

Effects are defined as .json files inside, and can be spawned with /customparticle <name>, for example /customparticle fire_bright.

Overview: Use Macros and Components to define your effects; use variables defined in the Variables page in order to have more advanced functionality. Look at existing effects for examples.

Models (not currently well supported) are defined in /Comet/models/ and each model must have its own folder; the name of the folder is how it'll be referenced in configurations. Check out the example "thingy" model as a reference.

In /Comet/textures are where you should place textures which you will use in particles. For simple textures, it must be a square image. If you want animation, you can have a wider texture. In this case, the texture's width must be a multiple of its height (for example 32 wide by 16 high, 48x16, etc).
- For example, /Comet/textures/miserycat.png can be referenced in configuration with just "miserycat"
- /Comet/textures/ring is referenced with ring.0, ring.1, etc. since it has multiple variations defined inside. The sprite index starts at 0. Check out how the ring sprite is used in explosion_ring for a usage example.

Finally, the outputted resourcepack is in /Comet/output/. Currently this is generated on server restart; extremely soon, a command will be added to do this without restarting the server.

Try out /bloodparticle, /explosionparticle, and /fireparticle commands, as well as spawning the individual effects which are defined in /Comet (for example /customparticle explosion_ring).

Comet supports javascript in most of its expressions. Right now, there are many user-friendly features missing which is why javascript is so prevalent in the example files. Don’t worry! You don’t need to know programming, the usage is very simple.

IMPORTANT: ADD A DECIMAL TO ALL NUMBERS. THIS WILL NOT BE NECESSARY LATER, but right now if you want to just have 7 somewhere, you need to use 7.0 instead. And make sure you remember quotes! Also, whenever specifying any text, such as in sub emitters or textures, you MUST put `\"` around the text. This will be made optional in the future. So for example if you want to specify for a particle to use a particle sprite, you must do:
```json
"sprite": "\"particle\""
```
