The various Free Radical games (TimeSpliters 1 thru 3 and Second Sight) all use variations of a custom .pak archive format to collect the assess used by the game.

The format itself is pretty simple and easy to parse and feature no compression, there however are many variations used across platforms and games.

The [TSPak.cs](TS ReSplit/Assets/Scripts/TSLoader/TSPak.cs) handles loading and parseing of all the known version and the tool Splitter in this repo can extract from them (and repack some)

# The Format variations
Each version is identified by a 4 byte magic at the start of the file, below shows what games and what platforms each format is used in.

| Game  | Platform  | Magic |
| ------------- | ------------- | ------------- |
| TimeSplitters | PS2 | P4CK |
| TimeSplitters 2 | PS2 | P4CK |
| TimeSplitters 2 | GC | P8CK |
| TimeSplitters 2 | XBox | P8CK |
| TimeSplitters 3 | PS2 | P5CK |
| TimeSplitters 3 | GC | P5CK |
| Second Sight | PC | P4CK (variation) |

# Format Spec
## P4CK
| Name | Offset | Type | Description |
| ------------- | ------------- | ------------- | ------------- |
| Magic | 0 | char[4] | A 4 char string to ID the file format |
| Dir Listing Offset| 4 | uint_32 | The offset to start of the file list |
| Dir Listing Length| 8 | uint_32 | The size in bytes of the file listing |


