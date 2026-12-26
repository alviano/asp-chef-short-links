# The Signal in 3D

There is a value for each point of the house: this is a surface!

Add an **Encode** ingredient, set the **Predicate** in its **Options** to `__vis__`, and use this content:
```javascript
{{= base64("e3srIHNlcGFyYXRvcigiLCAiKSB9fQp7CiAgZGF0YTogWwogICAge3s9IHt7ZiJ7IHg6ICR7WH0sIHk6ICR7WX0sIHo6ICR7U30gfSJ9fSA6IHNpZ25hbChYLFksUykgfX0KICBdLAogIG9wdGlvbnM6IHsKICAgIHdpZHRoOiAiMTAwJSIsCiAgICBoZWlnaHQ6ICI0NjBweCIsCiAgICBzdHlsZTogInN1cmZhY2UiLAogICAgc2hvd1BlcnNwZWN0aXZlOiB0cnVlLAogICAgc2hvd0dyaWQ6IHRydWUsCiAgICBrZWVwQXNwZWN0UmF0aW86IGZhbHNlLAogICAgdmVydGljYWxSYXRpbzogMC41LAogICAgY2FtZXJhUG9zaXRpb246IHsgaG9yaXpvbnRhbDogLTAuNiwgdmVydGljYWw6IDAuNCwgZGlzdGFuY2U6IDIuMSB9LAogICAgek1pbjogMCwKICAgIHpNYXg6IDEwMCwKICAgIHhMYWJlbDogIm1ldGVycyIsCiAgICB5TGFiZWw6ICJtZXRlcnMiLAogICAgekxhYmVsOiAic2lnbmFsIgogIH0KfQ==") }}
```

Then add a **@vis.js/Graph3d** ingredient.

Drag the surface to turn it. The top is the router, and the step is the wall.
