# Generators

Generators create brushes for you and keep the context of what you are making: a staircase stays a staircase you edit by its step height and depth, instead of a pile of separate brushes.

- Box
- Cylinder
- Capsule
- Stadium
- Hemisphere
- Sphere
- Torus
- Extruded shape (see [[Drawing 2D Shapes]])
- Revolved shape
- Linear stairs
- Spiral stairs
- Pathed stairs

![Stairs generator](https://github.com/RadicalCSG/com.chisel/raw/main/Documentation~/Images/stairs_generator.gif)

Create them with the create tool; its tool window shows in the bottom right of the scene view.

![Create tool](https://github.com/RadicalCSG/com.chisel/raw/main/Documentation~/Images/select_create_tool.gif)

## Converting to brushes

A generator can be converted to plain brushes with the button in its options. Brushes are the lowest level shapes: convex meshes you edit by moving, adding and removing vertices, edges and surfaces. A converted generator can't be turned back into a generator.

![Convert to brush](https://github.com/RadicalCSG/com.chisel/raw/main/Documentation~/Images/convert_to_brush.png)

![Brush editing](https://github.com/RadicalCSG/com.chisel/raw/main/Documentation~/Images/brush_editing.gif)
