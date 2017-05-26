**polygoninfo** contains information about each collision triangle's properties. There are only three fields in this jmp file: the collision material, a boolean value that represents if the triangle acts as a ladder or not, and an unknown boolean that is labeled "ignorepointer" according to the game's internal workings.

These fields are stored in a 4-bit-wide bitfield that is contained within a full 32-bit integer. Each triangle receives one such integer in the file, which is accessed by the triangle's index in the [[.mp file]]. The following bitmasks and right-shift values allow access to the values for each of these fields.

|       Field         |    Bitmask    | Right-Shift |
| ------------------- | ------------- | ----------- |
| Collision Material  | 0x00000003    |      0      |
| IsLadder            | 0x00000004    |      2      |
| IgnorePointer       | 0x00000008    |      3      |

# Collision Material

This determines how Luigi interacts with the triangle. As a result of the field's small size (only 2 bits), there are only 4 possible materials. Only two of these appear to be used.

| Field Value   |   Material    | Notes |
| ------------- | ------------- | ----- |
|      0        |    Normal     | Almost all collision uses this value. |
|      1        |    Ice        | This makes the floor slippery, and Luigi will slide. This appears to be used only in Cold Storage. |

# IsLadder

Based on this field's Japanese name (*hashigo*, meaning "ladder"), it would appear that this is supposed to make the triangle act as a ladder when set. However, **setting it seems to do nothing.** Luigi cannot scale walls when the boolean is set to true for all triangles. This may be the result of the field being dummied out and no longer used. It could also be the case that certain, as-yet unknown properties in the collision data must be configured properly for triangles to be used as ladders. 

# IgnorePointer

The purpose of this field is unknown. It appears to be set to 0 for most (if not all) triangles. The name may suggest that this field was just a placeholder for the last bit in the bitfield, to pad the field out to a round 4 bits instead of leaving it at 3. Changing the value of the field appears to do nothing.