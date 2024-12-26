Sprite Components define the texture a particle will show. This page will not go over model components.

### expression_sprite
```json
"expression_sprite": {
    "sprite": "\"particle\""
}
```
This is currently evaluated every tick and sets the particle to the sprite of whatever you set it to be. Note that you MUST put `\"` around the text, but this will be removed in the future.

### constant_sprite
Exactly like expression_sprite except is only evaluated once per particle.

### flipbook_sprite
```json
"flipbook_sprite": {
      "input": "particle.age",
      "sprites": [
        {
          "index": 0,
          "sprite": "\"ring.2\""
        },
        {
          "index": 10,
          "sprite": "\"ring.4\""
        },
        {
          "index": 15,
          "sprite": "\"ring.5\""
        },
        {
          "index": 20,
          "sprite": "\"ring.6\""
        }
      ]
    }
```

Using explosion_ring as an example here, this has a similar interpolant and data system to the gradient color component. At each point. Here for example, when the interpolant (particle.age) is 17, the texture will be ring.5.