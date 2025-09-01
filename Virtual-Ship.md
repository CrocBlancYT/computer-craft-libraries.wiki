# Virtual Ship
## How to load
*see [import](https://github.com/CrocBlancYT/computer-craft-libraries/wiki/import)*
```lua
local vship = dofile("vship.lua")
OR
local vship = import("https://raw.githubusercontent.com/CrocBlancYT/computer-craft-libraries/refs/heads/main/src/vship.lua")
```

## Functions
### Direction Vectors
```lua
local forward = vship.getLook()
local up = vship.getUp()
local right = vship.getRight()
```

### getAngularVelocity
```lua
local angles = vship.getAngularVelocity()
local dPitch = angles.pitch
local dYaw = angles.yaw
local dRoll = angles.roll
--untested
```

### transformToWorld
```lua
local worldPosition = vship.transformToWorld(shipyardPosition)
```

### transformToShip
```lua
local shipyardPosition = vship.transformToShip(worldPosition)
```

### getPositionAABB
```lua
local bounding_box_position = vship.getPositionAABB(cornerMin, cornerMax)
```

### getCenterOfMass
```lua
local CoM = vship.getCenterOfMass()
```

### blockChanged (yielding)
```lua
local worldPosition, shipyardPosition, changeMass = vship.blockChanged()
```