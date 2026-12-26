# A Function in Lua

The signal gets weaker with the distance, and the distance needs a square root. In ASP there are only whole numbers!
But a program can call functions written in Lua. They are known as *@-terms*, because their name starts with `@`.

Add a **Lua @-terms** ingredient with the following content:
```lua
function signal(dx, dy, walls)
  local distance = math.sqrt(dx.number^2 + dy.number^2)
  local value = 100 - 8 * distance - 25 * walls.number
  return math.floor(math.max(0, value))
end
```

It is not real physics, but it is good enough: 100 close to the router, 8 less for each meter, and 25 less for each wall.

The arguments are ASP terms, so we need `.number` to get their value. The function returns a whole number.
In the output, the code is in an encoded atom, ready for the next ingredient.
