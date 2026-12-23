# Import and export

## Import

`Ctrl+I`, or <img src="https://raw.githubusercontent.com/wiki/Verdantaunt/parametric-cad/icons/Import.png" width="28" alt=""> **Import** under INSERT, reads everything. Dropping a file on the window does the same.

| File | Becomes |
| --- | --- |
| STL, OBJ | A body. It has to be closed (watertight). You can cut, join and fillet it. |
| STEP | A body for each solid, with name, colour and place. A body has one colour in here, so it gets the one that covers most of it |
| SVG, DXF | A sketch. Click where it should lie. |
| .pcad | A linked [component](Bodies-and-components) |
| PNG, JPG | Use **Canvas**, **Trace a picture** or **Lithophane** in the INSERT list |

![The list under INSERT](https://raw.githubusercontent.com/wiki/Verdantaunt/parametric-cad/images/insert-list.png)

**Wrong size?** STL and OBJ have no units. If the part comes in 25.4 times too small, set the file units to inches. An SVG with sizes in mm, cm or inches keeps them, and one without is scaled to 50 mm. Turn text into paths before you save the SVG.

## Export

![The MAKE tab](https://raw.githubusercontent.com/wiki/Verdantaunt/parametric-cad/images/ribbon-make.png)

|  | Format | For |
| --- | --- | --- |
| <img src="https://raw.githubusercontent.com/wiki/Verdantaunt/parametric-cad/icons/Export.png" width="32" alt=""> | STL | Slicers. `Ctrl+E`. |
| <img src="https://raw.githubusercontent.com/wiki/Verdantaunt/parametric-cad/icons/Export3mf.png" width="32" alt=""> | 3MF | Slicers, with colours and units |
| <img src="https://raw.githubusercontent.com/wiki/Verdantaunt/parametric-cad/icons/ExportStep.png" width="32" alt=""> | STEP | Fusion, FreeCAD, SolidWorks, Onshape and other CAD |
| <img src="https://raw.githubusercontent.com/wiki/Verdantaunt/parametric-cad/icons/FileDxf.png" width="32" alt=""> | DXF | A sketch, a section, a flat pattern or a drawing |
| <img src="https://raw.githubusercontent.com/wiki/Verdantaunt/parametric-cad/icons/FilePdf.png" width="32" alt=""> | PDF | [Drawings](Drawings) and [stress reports](Stress-study) |
| <img src="https://raw.githubusercontent.com/wiki/Verdantaunt/parametric-cad/icons/Picture.png" width="32" alt=""> | PNG | A picture of the part, or a [render](Rendering) |
| <img src="https://raw.githubusercontent.com/wiki/Verdantaunt/parametric-cad/icons/Film.png" width="32" alt=""> | GIF | The part turning round |

![A spinning GIF made in the program](https://raw.githubusercontent.com/wiki/Verdantaunt/parametric-cad/images/gearbox-spin.gif)

## STEP to and from Fusion

This has been tried both ways with Fusion, and the sizes come out right.

| In the STEP file | How it is saved |
| --- | --- |
| Flat faces, holes, cylinders, cones, balls, rounded rims | Exact |
| Splines, ellipses, letters | Smooth curves that follow very closely |
| Threads, grips, twists, most lofts | Many small flat pieces |

After saving, the program says what became of the shapes.

Good to know:

- A STEP file never holds the sketches and steps behind a part. That goes for all CAD programs.
- An opened STEP part is made of fine triangles in here, at most about 0.03 mm off. Its round faces are remembered, so they are still round if you save it as STEP again.
- Parts with thousands of small faces, such as big threads, are slow in Fusion.
