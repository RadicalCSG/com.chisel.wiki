# Double Sided Surfaces

A material can make its surfaces drawn from behind too, for a fence, a leaf or a thin sheet seen from both sides.

- Set **Double Sided** in the material's Chisel surface settings (its output flags).
- Every surface drawn with that material also gets a back face, turned over, so it is lit correctly from either side.
- The back face is drawn but doesn't collide; the collider keeps one side.
