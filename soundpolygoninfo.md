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
|      1        |            |  |
|      2        |            |  |
|      3        |            |  |
|      4        |            |  |
|      5        |            |  |
|      6        |            |  |
|      7        |            |  |
|      8        |            |  |
|      9        |            |  |
|      10       |            |  |
|      11       |            |  |
|      12       |            |  |
|      13       |            |  |
|      14       |            |  |
|      15       |            |  |

# Sound Echo Switch

The purpose of this field is currently unknown. It may affect whether sound echoes when Luigi steps on the triangle.