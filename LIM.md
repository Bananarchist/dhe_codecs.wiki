The LIM file format is an optimized image format used for irregularly shaped images with transparent backgrounds. In Riviera for PSP, it is used for the faces of the characters displayed during dialogue sequences. The file format also supports multiple palettes.

# Structure
The LIM file format splits images into 16x16 pixel tiles, with the top half of the tile and the bottom half stored in different parts of the file, and then rows based on run lengths (edge to edge, using as little data as possible to represent alpha pixels). Each row is grouped into a chunk which describes several rows and their placement within the image.

The LIM file itself is split into a few sections: a 12 byte header, 36 byte image header, a set of 12 byte chunk descriptors which each describe how to assemble the image, the raw pixel data, and the palette(s).

## Header
    0x00-0x03: Number of chunks described
    0x04-0x07: Chunk data start offset
    0x08-0x0B: Image header start offset

## Image Header
It's possible that a number of unknown values in this file, though not all of them, are actually padding and the real format consists of three parts, an image info header, an image info section and an palette info section.

    0x00-0x03: Offset of image info within header
    0x04-0x07: Offset of palette info within header
    0x08-0x0B: Unknown
    0x0C-0x0F: Unknown
    0x10-0x13: Pixel data start offset (IDO)
    0x14-0x17: Unknown
    0x18-0x1B: Unknown
    0x1C-0x1D: Palette entries
    0x1E-0x1F: Unknown
    0x20-0x23: Offset to first palette data

Determining the number of palettes (and thus how many images are actually contained) can be done taking the palette entries value and shifting it >> by eight, but it's entirely possible one of the unknown entries in the header is a concrete value of the number of palettes.

## Chunk Descriptors
    0x00-0x01: Tile counter (TC)
    0x02-0x03: Section identifier (SID)
    0x04-0x05: Tile column (Y)
    0x06-0x07: Row number (X)
    0x08-0x09: Tiles to Read (TTR)
    0x0A-0x0B: Unknown

Each chunk describes a row of tiles from an 8192 byte (0x2000 bytes) segment of the pixel data. The tile counter keeps track of how many tiles have been read in the chunk thus far, and is how an algorithm would keep track of when it would need to seek to a new section. The section identifier helps with seeks: `file.seek(IDO + SID * 0x2000, FROM_FILE_START)` One would then read TTR tiles, and output them to the coordinates in the image determined by the tile row and tile column, both multiplied by sixteen to ascertain the X,Y coordinates in the image. 

Pseudocode:

    for each SID:
        tile = unsigned byte array[256]
        seek in LIM to IDO
        seek in LIM forward (SID * 0x2000)
        seek in LIM forward (TC * 128)
        TTR times:
            read 128 bytes into tile
            seek in LIM forward (0xF80)
            read 128 bytes into tile
            seek in IMAGE to (Y*16*WIDTH) + (X*16)
            copy palette[tile] to image 
            seek backward (0x1000)

An example of a constructed image, with tiles and segments outlined:

![LIM Image Construction Example](http://lacrimacastle.net/images/0308ac.png)
## Pixel Data
Pixel data is stored as byte references into the palette, and grouped into 16x8 tiles. To read a tile, read sixteen bytes into an array, then the next sixteen bytes and so on, eight times, for a total of 128 bytes and a 16x8 tile. Then one has to seek 0xF80 bytes ahead to get the bottom half of the tile, which is read in the same manner, thus creating a 16x16 pixel tile. 

## Palette Data
The palette is stored as a set of 4-byte color values, in BGRA format. 