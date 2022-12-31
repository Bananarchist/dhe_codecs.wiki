The TPL file format stores texture data as well as sprite sheet information. Because there is no magic number associated with this, or strong section identifiers, it is hard to pull these out of non-indexed/unlabeled archives.

## File Header
```
00-03    Texture count (TC)
04-07    Texture header offset
```

## Texture Header
There will TC texture header entries
```
00-03    Texture Information Offset
04-07    Palette Information Offset (0x0 in case this describes sprite data)
```

## Texture Information
Contains information about the texture data
```
00-01    Height (Often including a lot of transparent vertical padding)
02-03    Unknown
04-05    Width
06-07    Format (0x4 = nibble indexing, 0x5 = byte indexing, 0xFFFF = sprite information)
08-0B    Texture data offset
```

## Palette Information
```
00-01    Colors
02-03    Mode (0x3 = RGBA)
04-07    Palette data offset
```

## Texture Data
Texture data is stored in 16x8 tiles (32x8 when Format=0x4)
