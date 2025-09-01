# Binary
## How to load
*see [import](https://github.com/CrocBlancYT/computer-craft-libraries/wiki/import)*
```lua
local bin = dofile("binary.lua")
OR
local bin = import("https://raw.githubusercontent.com/CrocBlancYT/computer-craft-libraries/refs/heads/main/src/binary.lua")
```

## Functions
### new
```lua
local b = bin.new{true, false, ...}
```

### fromNumber
```lua
local b = bin.fromNumber(128)
OR
local b = bin.fromNumber(0x80)
```

### fromCharacter
```lua
local b = bin.fromCharacter("z")
```

# Binary object
## Functions

### shift
```lua
local div2 = b:shift(-1)
```

### invert
```lua
local not_b = b:invert()
```

### toCharacter
```lua
local char = b:toCharacter()
```

### toNumber
```lua
local number = b:toNumber()
```

### toSave
```lua
local save = b:toSave()
-- {__type == "binary", [i] = b[i]}
```

### + - / *
```lua
local add = b1 + b2
local sub = b1 - b2
local b1_and_b2 = b1 * b2
local b1_xor_b2 = b1 / b2
```

## Structure
```lua
{[1] = true | false ..}
```


