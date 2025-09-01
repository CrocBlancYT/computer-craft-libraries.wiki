# Quaternion
## How to load
*see [import](https://github.com/CrocBlancYT/computer-craft-libraries/wiki/import)*
```lua
local quaternion = dofile("quaternion.lua")
OR
local quaternion = import("https://raw.githubusercontent.com/CrocBlancYT/computer-craft-libraries/refs/heads/main/src/quaternion.lua")
```

## Functions
### new
```lua
local q = quaternion.new(w, x, y, z)
OR
local q = quaternion.new{w=w, x=x, y=y, z=z}
```

### fromAxisAngle
```lua
local axis, angleAroundAxis = vector.new(0,1,0), math.rad(90)
local q = quaternion.fromAxisAngle(axis, angleAroundAxis)
```

### fromMatrix
```lua
local q = quaternion.fromMatrix({
    {1,0,0},
    {0,1,0},
    {0,0,1}
})
```

### fromVectorToVector
```lua
local from, to = vector.new(1,0,0), vector.new(1,1,1)
local q = quaternion.fromVectorToVector(from, to)
--untested
```

### fromEuler
```lua
local xyz = {x=0, y=math.rad(90), z=0}
local order = "zyx"
local q = quaternion.fromEuler(xyz, order)
```


# Quaternion object
## Functions

### toMatrix
```lua
local m = q:toMatrix()
```

### transformVector
```lua
local rotatedVector = q:transformVector(vector.new(1,0,0))
```

### toSave
```lua
local save = q:toSave()
```

### inverse
```lua
local q = q:inverse()
```

### combining quaternions
```lua
local q = q1 * q2
```

### toAxisAngle
```lua
local axis, angle = q:toAxisAngle()
```

### to euler angles
```lua
local angles = q:toEulerXYZ()
local angles = q:toEulerZYX()
local angles = q:toEulerYXZ()
local angles = q:toEulerZXY()
```

## Structure
```lua
{
    w: number
    x: number
    y: number
    z: number
    magnitude: number
    unit: quaternion
}
```

