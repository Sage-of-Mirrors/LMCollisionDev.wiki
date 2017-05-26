**soundpolygoninfo** contains information about each collision triangle's sound properties. There are two fields in this jmp file: sound material and a field labeled "sound echo switch."

These fields are stored in an 8-bit-wide bitfield contained within a 32-bit integer. Each triangle has a corresponding integer in the file, accessed through the triangle's index in the [[.mp file]]. The following bitmasks and right-shift values allow access to the individual values of the fields.

|       Field        |    Bitmask    | Right-Shift |
| ------------------ | ------------- | ----------- |
| Sound Material     |   0x0000000F  |      0      |
| Sound Echo Switch  |   0x00000070  |      4      |

# Sound Material

The value of the sound material determines what sound will be played when Luigi walks on it. There are 16 possible values in this field, but not all of them are used for collision.

**This documentation is currently under construction, pending identification of each value.**

| Field Value   |   Material    | Notes |
| ------------- | ------------- | ----- |
|      0        |    Normal     | Standard footstep noise. |
|      1        |    Carpet A       | Standard carpet sound. |
|      2        |    Carpet B        | Same as the first.  |
|      3        |    Grass        | Grass sound used for outside areas. |
|      4        |    Wood        | Wood sound, used for planks and some rooms. |
|      5        |    Tile        | Sounds like a tile flooring. Not sure if used. |
|      6        |    Carpet C       | A fluffier sounding carpet. |
|      7        |    Key/Coin        | The sound keys and coins make when bouncing around. |
|      8        |    Equipment Toggle A       | Sound made when equiping/unequiping the poltergust. |
|      9        |    Equipment Toggle B       | Same as the last. |
|      10       |    Poison Mushroom A        | Sound made by a poision mushroom when bouncing around. |
|      11       |    Poison Mushroom B       | Similar to the last but higher pitched. |
|      12       |    Metal A        | A metallic sounding material. |
|      13       |    Metal B        | Another metallic sound. |
|      14       |    Snare        | A snare drum sound. |
|      15       |    Flashlight        | The sound made when turning the flashlight off and on. |

# Sound Echo Switch

The purpose of this field is currently unknown. It may affect whether sound echoes when Luigi steps on the triangle.