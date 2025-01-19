Macros are a way to make your configuration simpler and can simplify complexity.

The very simple type of macro is in the format "x" : "y" under the "macros" object. You can reference any of the example files such as fire_bright to see this.
All that this does is allow you to use "x" in your configuration and it will be automatically replaced with "y". For example, variables which are used across multiple lines like "size" or "fire_spread" can be combined with a simple macro, such as in fire_bright. Note that these support javascript just like almost everything else. 

Note that currently these do not have any sort of optimization, and a different "variables" feature is planned for the future.

The more complex type of macro can be seen in fire_bright, with this:
```json
"size": {
      "type": "hermite",
      "input": "particle.age",
      "x": [0,25],
      "y": [3,0]
    }
```

Let's break this down:
- "hermite" in this case refers to a specific way to interpolate between points. What this means is we have an input (x) and it will return an output (y) which interpolates smoothly between points defined with (x,y).
- "input" here acts as the "x value" of the function. Note that this supports javascript.
- "x" and "y" refer to points which will be interpolated between. Reading this with context, these basically mean "when the particle's age is 0, the size should be 3; when the particle's age is 25, the size should be 0". What this macro does is replace any instance of "size" with an expression which takes in the particle's age and outputs some number. The "input" is independent for each particle/emitter.

Instead of "hermite" you can also use "catmull" or "linear" in the same manner.