# Decals

A decal projects a material onto the surfaces it reaches (GameObject > Chisel > Create Decal, or Add Component > Chisel > Decal).

- **Box** decals project their image through a box, along its forward (+Z) axis. Surfaces turned further than the **Max Angle** from the direction the image comes from don't take it.
- **Projection**: orthographic keeps the image's size at every depth; perspective projects it from a point behind the box, like a projector (with a field of view).
- **Transparent** decals are drawn over the surfaces they cover. **Opaque** decals replace the surface in the rendered mesh where they cover it; the collider keeps the original surface.
- **Repeat** (x and y) repeats the image across the box.
- **Image**: the whole texture, or a tile of the material's hotspot layout (an image in a trim sheet), picked from the layout. A tile can't repeat by wrapping, so a repeated tile becomes a tile of the box for every image, the last row and column cut short.
- **Target** limits a decal to one surface of a brush (or all of one brush's surfaces).
- A decal belongs to the model it is a child of; a decal outside any model draws on every model in its scene.
- Overlapping transparent decals are drawn in the order of the hierarchy.
- Decals are part of the CSG output, so they follow the surfaces when brushes change.

See also [[Trim Decals]] and [[Hotspot Mapping]].
