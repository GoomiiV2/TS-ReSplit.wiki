TimeSplitters 2 used differn't texture formats depending on the platform.

| Platform | Format |
|---------------|---------------|
| PS2 | Custom Indexed Format |
| GC |  |
| Xbox | DXT |

## Custom Indexed Format
The PS2 version used a custom format that used an internal 256 color palette per texture.

The format for the custom format used on the PS2 is as below:
| Name | Offset | Type | Description |
| ------------- | ------------- | ------------- | ------------- |
| Magic | 0 | char[4] | A 4 char string to ID the file format |