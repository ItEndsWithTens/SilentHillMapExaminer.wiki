Silent Hill's coordinate system appears to be consistent with the one described in Sony's "File Formats" document. The March 2000 revision, chapter 2, page 2-4, describes a scheme used in PLY files that also seems to apply in other contexts, this game's world coordinates being one of them. It's unusual, and relative to the map view, accessed with the triangle button in game, is oriented as follows:

    Positive X points toward the top of the screen
    Positive Z points toward the right
    Positive Y points into the screen

Which means, when looking at the map of Old Silent Hill (the game's opening area and the first map you collect), +X points north, +Z points east, and +Y points down. Other area maps may seem confusing thanks to differing compass directions, e.g. the school still has X pointing to the top of the screen, Z to the right, and Y into the screen, but as shown by the compass, said map is oriented so that north points to the right. Positive X is then pointing west, and positive Z is north. Thinking of the axes as relative to the screen, and not the map itself, may help clarify the issue.

This tool and documentation make the unconventional assignment of X to the top-bottom axis, primarily on the basis of the game's rotations: a yaw of 0 aims Harry north, along Bachman Road. According to typical 3D graphics conventions, yaw 0 points toward positive X. Furthermore, starting with that assumption allows other conventions to work in Silent Hill as expected, namely usage of the terms "pitch", "yaw", and "roll". Typically, in a Y-up coordinate system, the definitions are:

    Pitch is rotation about Z
    Yaw is rotation about Y
    Roll is rotation about X

Positive rotations usually go counter-clockwise, as seen facing the negative direction of a given axis. Silent Hill's engine obeys this, assuming the axes are labeled as mentioned earlier.

This tool's overlay camera follows a more traditional Y-up, right-handed coordinate system, which means that relative to a top-down perspective like the map view:

    Positive X points toward the right of the screen
    Positive Z points toward the bottom
    Positive Y points out of the screen

Rotations follow the usual convention, pitch being Z, yaw being Y, and roll being X, with positive rotations again going counter-clockwise when facing the negative direction of the axis.

Two wrinkles introduced by the difference in coordinate system between the game and this tool are that rotation about the vertical axis is reversed, and that the neutral device coordinates of a given vertex need their Y component inverted before drawing. Otherwise things should be compatible with minimal fuss.