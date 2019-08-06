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
| Magic | 0 | uint | An ID for the format (or a flag maybe, seems to always be 1) |
| Flags | 4 | uint | Unknown |
| Width | 8 | uint | Width of the image |
| Height | 12 | uint | Height of the image |
| Palette | 16 | uint[256] | The palette for the image, 256 RGBA8 colors |
| Pixels | 272 | byte[Width * Height] | an array of byte indexes into the palette |

The CLUT entries are swizzled, so you need to swap bits 3 and 4 on the index for them.
eg if you are loading CLUT entry 8 then it should be placed as entry 16.

To get the color for a pixel you need to use the byte value to lookup into the palette array to get the color for that image.