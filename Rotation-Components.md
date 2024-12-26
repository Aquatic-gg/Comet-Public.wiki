Rotation components just define the rotation of a particle. Internally, this is a quaternion rotated by X, Y, Z. Currently, the only component is expression_rotation and can be used like this:
```json
"expression_rotation": {
      "x": "0.0",
      "y": "0.0",
      "z": "particle.random * Math.PI * 2"
    }
```