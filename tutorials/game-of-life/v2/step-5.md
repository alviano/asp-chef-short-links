# Draw the World

Add an **Encode** ingredient, set the **Predicate** in its **Options** to `__json__`, and use this content:
```javascript
{{= base64("e3srIHNlcGFyYXRvcigiLCAiKSB9fQp7CiAgZGltZW5zaW9uczogeyB3aWR0aDogMzIyLCBoZWlnaHQ6IDMyMiB9LAogIGhlaWdodDogMzMyLAogIG9iamVjdHM6IFsKICAgIHsgdHlwZTogcmVjdCwgb3JpZ2luWDogbGVmdCwgb3JpZ2luWTogdG9wLCBsZWZ0OiAwLCB0b3A6IDAsIHdpZHRoOiAzMjIsIGhlaWdodDogMzIyLCBmaWxsOiAnI2U5ZWNlZicgfSwKICAgIHt7PSB7e2YieyB0eXBlOiByZWN0LCBvcmlnaW5YOiBsZWZ0LCBvcmlnaW5ZOiB0b3AsIGxlZnQ6ICR7Mis0MCpDfSwgdG9wOiAkezIrNDAqUn0sIHdpZHRoOiAzOCwgaGVpZ2h0OiAzOCwgcng6IDYsIHJ5OiA2LCBmaWxsOiAnIzJmOWU0NCcgfSJ9fSA6IGxpdmluZyhSLEMpIH19CiAgXQp9") }}
```

Then add a **Fabric.js** ingredient.

The glider glides! It moves by one cell, down and to the right, every four seconds. When it leaves from one side, it comes back from the other.
