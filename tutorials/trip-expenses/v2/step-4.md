# Draw a Chart

Let's check the numbers with our eyes. **Chart.js** wants a JSON object that describes the chart.
We take an example from its website, and replace the data with queries on our model, between double curly brackets.

Add an **Encode** ingredient, set the **Predicate** in its **Options** to `__chart__`, and use this content:
```javascript
{{= base64("ewogIHR5cGU6ICdiYXInLAogIGRhdGE6IHsKICAgIGxhYmVsczogW3t7PSB7e2YiJyR7WH0nLCJ9fSA6IHBhaWQoWCxfKSB9fV0sCiAgICBkYXRhc2V0czogWwogICAgICB7IGxhYmVsOiAnUGFpZCcsIGRhdGE6IFt7ez0gc2hvdyh7e2YiJHtQfSwifX0sIFgpIDogcGFpZChYLFApIH19XSwgYmFja2dyb3VuZENvbG9yOiAnIzFjN2VkNicgfSwKICAgICAgeyBsYWJlbDogJ0ZhaXIgc2hhcmUnLCBkYXRhOiBbe3s9IHNob3coe3tmIiR7U30sIn19LCBYKSA6IHNoYXJlKFgsUykgfX1dLCBiYWNrZ3JvdW5kQ29sb3I6ICcjY2VkNGRhJyB9LAogICAgXQogIH0sCiAgb3B0aW9uczogeyBhc3BlY3RSYXRpbzogMi42LCBzY2FsZXM6IHsgeTogeyBiZWdpbkF0WmVybzogdHJ1ZSB9IH0gfQp9") }}
```

Then add a **Chart.js** ingredient.

Ada and Dario paid more than their share. The others owe them money.
