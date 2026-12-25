# The House

Copy the following facts in the **Input panel**:
```asp
house(12,8).
wall(7).
socket(1,1). socket(3,8). socket(6,4). socket(8,2). socket(9,7). socket(12,5).
device("TV",2,3). device("Desk",11,7). device("Kitchen",10,1). device("Bed",3,7).
routers(1).
```

The house is 12 meters by 8, and a point is given by its distance from two sides.
A thick wall goes from side to side after the first 7 meters. The router needs a power socket, and there are six.
