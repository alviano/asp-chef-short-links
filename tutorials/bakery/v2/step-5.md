# The Plan on the Wall

The bakery needs a plan that people can read. First, a timeline. Add an **Encode** ingredient, set the **Predicate** in its **Options** to `__vis__`, and use this content:
```javascript
{{= base64("e3srIHNlcGFyYXRvcigiLCAiKSB9fQp7CiAgZ3JvdXBzOiBbIHsgaWQ6ICdrbmVhZCcsIGNvbnRlbnQ6ICdCYWtlcicgfSwgeyBpZDogJ2Jha2UnLCBjb250ZW50OiAnT3ZlbicgfSBdLAogIGl0ZW1zOiBbCiAgICB7ez0ge3tmInsKICAgICAgZ3JvdXA6ICcke0F9JywgY29udGVudDogJyR7UH0nLAogICAgICBzdGFydDogJzIwMjYtMDktMTRUJHtTLzYwKzU6JTAyZH06JHtTXDYwOiUwMmR9JywgZW5kOiAnMjAyNi0wOS0xNFQkeyhTK0QpLzYwKzU6JTAyZH06JHsoUytEKVw2MDolMDJkfScKICAgIH0ifX0gOiB0YWtlcyhQLEEsRCksIF9fdmFsdWVfXyhzdGFydChQLEEpLFMpIH19CiAgXSwKICBvcHRpb25zOiB7IHN0YWNrOiBmYWxzZSwgc3RhcnQ6ICcyMDI2LTA5LTE0VDA0OjUwJywgZW5kOiAnMjAyNi0wOS0xNFQwNzowMCcgfSwKfQ==") }}
```

Then add a **@vis.js/Timeline** ingredient. The baker and the oven have a row each, and the day starts at 5:00.

Now what to make, and the flour to mix. Add another **Encode** ingredient, set the **Predicate** in its **Options** to `__md__`, and use this content:
```markdown
{{= base64("IyMgVG9tb3Jyb3cKCnt7CiAgI3Nob3cgdGgoIlByb2R1Y3QiLCAiUGllY2VzIikuCiAgI3Nob3cgdHIoUCwgTikgOiBfX3ZhbHVlX18obWFkZShQKSxOKS4KICAjc2hvdyBzb3J0KDEpLgp9fQoKKipUaGUgZmxvdXIgdG8gbWl4KioKCnt7CiAgI3Nob3cgdGgoIktpbmQiLCAiS2lsb3MiLCAiRXhhY3RseSIpLgogICNzaG93IHRyKEssIEByb3VuZChWLDIpLCBYKSA6IF9fdmFsdWVfXyhraWxvcyhLKSxYLFYpLgogICNzaG93IHNvcnQoMSkuCn19CgpFdmVyeXRoaW5nIGlzIHJlYWR5IHt7PSBUIDogX192YWx1ZV9fKGVuZCxUKSB9fSBtaW51dGVzIGFmdGVyIGZpdmUgbydjbG9jay4=") }}
```

Then add a **Markdown** ingredient, and set the **Predicate** in its **Options** to `__md__`.

Change a number in the input, for example the eggs: all the plan changes.
