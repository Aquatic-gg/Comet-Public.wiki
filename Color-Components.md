Color components currently only work with text display particles.
### constant_color
```json
"constant_color": {
    "color": "new Color(255, 255, 255, 255)"
}
```

This format is subject to change; this is the way to define a color, which is just RGBA. Note that if you use all integers, you MUST have the values range from 0 to 255. If you use ANY non integer values, you MUST have them be between 0.0 and 1.0. These also support javascript and is currently evaluated every tick. Check out blood_splatter.json for usage of this.

### gradient_color
```json
"gradient_color": {
      "interpolant": "particle.age",
      "data": [
        {
          "index": 0,
          "color": "new Color(255, 255, 200, 255)"
        },
        {
          "index": 5,
          "color": "new Color(255, 255, 122, 255)"
        },
        {
          "index": 10,
          "color": "new Color(255, 124, 0, 255)"
        },
        {
          "index": 15,
          "color": "new Color(45, 45, 45, 255)"
        },
        {
          "index": 20,
          "color": "new Color(40, 40, 40, 255)"
        },
        {
          "index": 30,
          "color": "new Color(35, 35, 35, 0)"
        }
      ]
    }
```

Now what's going on here? The "interpolant" is the value which is as the input for the process of choosing a color. Then, every data point has an index (which can be a non-integer value) and the result is a linear interpolation of the closest 2 colors. For example, if particle.age was 27, the resulting color would be between (40, 40, 40, 255) and (35, 35, 35, 0). Essentially, this lets you create gradients. Note that the interpolant supports javascript and so do the datapoints in the same way that constant_color does. "index" does NOT support javascript.
