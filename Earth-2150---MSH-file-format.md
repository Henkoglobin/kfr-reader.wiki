# What we know so far

- There are 1149 files in a standard Meshes.wd file (taken from the Steam version of TMP)
- TMP and LS (at least the Steam versions) ship with the same Meshes.wd

- Every MSH file has a 4-byte prefix
    - 955 files have the prefix 0xFFA1D020
    - [194 files have the prefix 0xFFA1D030](Earth-2150---MSH-files-with-prefix-0xFFA1D030)

The four bytes following the prefix seem to be an index. It's counting up for some models (LCUFG1.msh has `0x2c`, LCUFG2.msh has `0x2d`, LCUFG3.msh has `0x2e`). All files with the 0xFFA1D030 prefix have the index `0x01 0x00 0x00 0x00`, while all other files have unique values.

The files are in [Little Endian format](https://en.wikipedia.org/wiki/Endianness#Little-endian), which is the native format for Windows. This allows us to use [BitConverter.ToInt32()](https://docs.microsoft.com/en-us/dotnet/api/system.bitconverter.toint32?view=netcore-2.2) to convert bytes to integers.

The Endianness can be observed when looking for the textures used in a mesh. For example, LCUFG1.msh (the LC Fat Girl c2) specifies the texture `Textures\SIDECOLOR.tex` (found at address 0x0046af of the file). The four bytes immediately before that specify the length of that string: `0x16 0x00 0x00 0x00`, which, in little-endian, is equal to 22 - the length of the string.

