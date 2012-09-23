The AFS file format is a container format. It is used in a number of games, by Sting! and other developers alike, across a number of systems.

# Structure
The AFS container structure consists of an eight byte header, followed by a file offset and size pairs, file name offsets and then the data itself.

## Header
    0x00-0x03: "AFS " (AFS followed by a null character), 0x41465300
    0x04-0x07: File count

Following this is the file name offsets and sizes, each taking eight bytes.