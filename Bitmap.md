# Bitmap
### load
```lua
local bitmap_obj = bitmap.load("file-name.bmp")
```

# Bitmap object
```lua
Bitmap object
{
        fileName: string,
        fileSize: number,

        width: number,
        height: number,

        img: table,
        headers:  table
        bin: string,
}

img
{ [y][x] = {R,G,B} }

headers
{
        type: number,
        fileSize: number,
        reserved: number,
        offset: number,
        DIB_header_size: number,
        width: number,
        height: number,
        colorPlanes: number,
        bitsPerPixel: number,
        compressionMethod: number,
        rawSize: number,
        horizontalResolution: number,
        verticalResolution: number,
        colorsInPalette: number,
        importantColors: number,
}

```

### unload
```lua
local raw = bitmap_obj:unload()

local handle = io.open("output.bmp", "wb")
handle:write(raw)
handle:close()
```

### setPixel
```lua
bitmap_obj:setPixel(x,y, R,G,B)
```

### getPixel
```lua
local RGB = bitmap_obj:getPixel(x,y)
```