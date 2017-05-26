This wiki contains information about the collision format used by the 2001 GameCube game *Luigi's Mansion.* It is stored here for reference purposes.

# Overview

The format consists of three separate files stored within a map's archive.

The actual collision mesh is stored in a file on the archive's root called **col.mp**.

Collision and sound properties are stored in the jmp folder (map<num>/jmp) as **polygoninfo** (for general properties) and **soundpolygoninfo** (for sound properties). It should be noted that these two files share the same format as the other files in the jmp folder, including enemyinfo (which defines the ghosts in the map) and characterinfo. As such, polygoninfo and soundpolygoninfo can be edited with any program that supports the editing of other jmp files if so desired.

# Table of Contents
* [[.mp file]] (Collision mesh and collision grid data)
* [[polygoninfo]] (Primary collision properties)
* [[soundpolygoninfo]] (Sound properties)