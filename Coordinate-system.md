Silent Hill's coordinate system appears to be consistent with the one described in Sony's "File Formats" document. The March 2000 revision, chapter 2, page 2-4, describes a scheme used in PLY files that also seems to apply in other contexts, this game's world coordinates being one of them. It's unusual, and relative to the the top-down map screen, accessed with the triangle button in game, is oriented as follows:

    Positive X points toward the right of the screen
    Positive Y points into the screen
    Positive Z points toward the top of the screen

Which means when considering the layout of Old Silent Hill (the game's opening area), +X points east, +Y points down, and +Z points north. Other area maps may seem confusing thanks to differing compass directions, e.g. the school still has X pointing to the right, Y into the screen, and Z pointing to the top, but as shown by the compass, said map is oriented so that north points to the right. Positive X is then pointing north, and positive Z is west. Thinking of the axes as relative to the screen, and not the map itself, may help clarify the issue.

This tool's overlay camera follows a more traditional Y-up, right-handed coordinate system, which means that relative to a top-down perspective like the map view:

    Positive X points toward the right of the screen
    Positive Y points out of the screen
    Positive Z points toward the bottom of the screen

Again relative to Old Silent Hill, +X points east, +Y points up, and +Z points south.

Rotations in both systems follow the convention of increasing values rotating counter-clockwise, as seen when facing the negative direction of a given axis. Both the game and this tool treat rotations as relative to objects' local coordinate space, but thanks to differing ideas of which way yaw 0 points (Silent Hill points north, this tool points east), they treat the terminology of rotation differently. In Silent Hill:

    Pitch is rotation about the local X axis
    Yaw is rotation about local Y
    Roll is rotation about local Z

In terms of the overlay:

    Pitch is rotation about the local Z axis
    Yaw is rotation about local Y
    Roll is rotation about local X

What this all means in practical terms is that for 3D coordinates, conversion from one format to the other requires simply negating the Y and Z components of a vector. To convert rotations from Silent Hill format, just subtract 90 from the yaw; to convert to Silent Hill format, add 90. The Y axes of the two systems oppose one another, so technically rotations go in opposite directions, but the simple subtraction is enough to do the trick. Pitch treats increasing values as rotating in the same direction in both formats, as does roll, so those values need no adjustment.