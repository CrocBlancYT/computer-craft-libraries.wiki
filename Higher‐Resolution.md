# High-res
## How to load
*see [import](https://github.com/CrocBlancYT/computer-craft-libraries/wiki/import)*
```lua
local screen = dofile("high-res.lua")
OR
local screen = import("https://raw.githubusercontent.com/CrocBlancYT/computer-craft-libraries/refs/heads/main/src/high-res.lua")
```

## Functions
```lua
local buffer = screen.new(term, [pixelColor, backgroundColor])
```

# Buffer
*see [demo](https://github.com/CrocBlancYT/computer-craft-libraries/blob/main/demo/demo.high-res.lua) for examples*
## Functions

### refresh
```lua
buffer.refresh() -- applies the buffer to the term
```

### clear
```lua
buffer.clear() -- empties the buffer
```

## Structure
buffer
```lua
{
      [x][y] = true | false | nil
      clear: function
      refresh: function
}

```