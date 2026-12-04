# EX.No.2.1  CREATE A 3D SOLID MODEL FROM ISOMETRIC DRAWING
## Date:16-10-2026

## AIM
To create a 3D solid model from the given isometric drawing using Autodesk Fusion 360 by
applying sketching, extrude, hole, and other modelling tools.

## REQUIREMENTS
1. Computer or Laptop: A desktop computer or laptop is required to run Autodesk Fusion
360 and create the 3D model.
2. Processor: A modern multi-core processor, such as Intel Core i5 or an equivalent AMD
processor, is recommended for smooth modelling operations.
3. RAM: A minimum of 8 GB RAM is recommended, while 16 GB RAM provides better
performance when working with complex models.
4. Graphics: An integrated or dedicated graphics processor that supports the requirements
of Autodesk Fusion 360 is needed to display and rotate the 3D model.
5. Storage: Sufficient free disk space is required to install Fusion 360 and save project files.
6. Display: A monitor with adequate resolution is needed to view the drawing, dimensions,
sketches, and 3D model clearly.
7. Mouse and Keyboard: A mouse 
## PROCEDURE
Step 1: Open Autodesk Fusion 360
1. Switch on the computer and open Autodesk Fusion 360.
2. Sign in to your Autodesk account if required.
3. Click New Design to create a new design file.
4. Select the correct units, usually millimetres (mm), for the engineering drawing.
5. Save the design with a suitable name, such as 3D_Solid_Model.
Step 2: Study the Isometric Drawing
1. Carefully observe the given isometric drawing and identify the overall shape of the
component.
2. Note the major dimensions, including the overall length of 100 mm, the main block height
of 50 mm, and the cylindrical portion of diameter Ø50 mm.
3. Identify the different features of the model:
○ Main rectangular base or block.
○ Large cylindrical projection at the front.
○ Raised upper block with an inclined face.
○ Circular raised feature of diameter Ø20 mm.
○ Small square projection on the upper surface.
4. Observe the 45° inclined surface and the positions of the raised features.
5. Use the given dimensions to create the model accurately.
Step 3: Create the Main Rectangular Block
1. Click Create Sketch from the toolbar.
2. Select the appropriate plane, such as the XY plane.
3. Choose the Rectangle tool from the Sketch menu.
4. Draw a rectangle representing the footprint of the main block.
5. Use the Sketch Dimension (D) tool to enter the required length and width according to
the drawing.
6. Click Finish Sketch to complete the 2D profile.
7. Select Solid → Create → Extrude.
8. Enter the required height based on the drawing dimensions.
9. Select Operation: New Body or Join, as appropriate.
10. <img width="937" height="590" alt="Screenshot 2026-10-16 220331" src="https://github.com/user-attachments/assets/cc557a7c-3b72-4ba6-9b0d-ae7b80f72274" />

11. Step 4: Create the Large Cylindrical Projection
1. Select the appropriate vertical face or reference plane where the large cylinder is
located.
2. Click Create Sketch.
3. Choose the Circle tool and draw a circle on the required face.
4. Use the Sketch Dimension tool to set the circle diameter to Ø50 mm.
5. Position the circle according to the isometric drawing.
6. Click Finish Sketch
7. <img width="916" height="615" alt="Screenshot 2026-10-16 220430" src="https://github.com/user-attachments/assets/b360b8ea-e468-4182-9315-2250c2f057a9" />

8. 7. Select the circular profile and click Extrude.
9. Enter the required cylindrical projection length using the drawing as a reference.
10. Select Join if the cylinder must be connected to the main block.
11. Click OK to create the cylindrical feature.
12. <img width="722" height="668" alt="Screenshot 2026-10-16 220917" src="https://github.com/user-attachments/assets/62ed266e-cec0-4285-b734-82479e11d4fb" />

Step 5: Create the Upper Raised Block
1. Select the upper face of the main rectangular block.
2. Click Create Sketch and choose the Rectangle tool.
3. Draw the profile of the raised upper block.
4. Enter the required length and width using the dimensions shown in the drawing.
5. Position the profile correctly on the main block.
6. Click Finish Sketch.
7. <img width="657" height="622" alt="Screenshot 2026-10-16 220544" src="https://github.com/user-attachments/assets/c6b17cf4-5932-46d8-a91e-4e94a2a06fba" />

8. Select the profile and use Extrude to create the raised solid.
9. Enter the required height according to the drawing.
10. Select Join to combine the raised block with the main body.
11. Click OK to complete the feature.
12. <img width="448" height="642" alt="Screenshot 2026-11-25 233000" src="https://github.com/user-attachments/assets/641aa679-1bd0-4367-8263-7c0c032e200d" />

Step 6: Create the Inclined Surface
1. Select the appropriate side face of the raised block.
2. Click Create Sketch to draw the side profile of the inclined portion.
3. Use the Line tool to draw the sloping boundary.
4. Apply the dimensions and the 45° inclination indicated in the drawing.
5. Complete the profile by connecting the lines to form a closed shape.
6. Click Finish Sketch.
7. Use the appropriate solid-modelling operation to remove or reshape the material and
create the inclined face. For example, use Extrude Cut if the inclined profile represents
material to be removed.
8. Enter the required depth and check the preview.
9. Click OK to complete the inclined feature.
Note: The exact operation depends on how the sketch intersects the raised block. The finished
surface must match the isometric drawing.
Step 7: Create the Circular Raised Feature
1. Select the top face of the right-hand portion of the main block.
2. Click Create Sketch.
3. Select the Circle tool and draw a circle at the position shown in the drawing.
4. Use the Sketch Dimension tool to set the diameter to Ø20 mm.
5. Position the circle using the specified offsets from the edges.
6. 6. Click Finish Sketch.
7. Select the circular profile and click Extrude.
8. Enter the required height of the raised circular feature.
9. Select Join to connect it to the main block.
10. Click OK to complete the feature.
Step 8: Create the Small Square Projection
1. Select the upper-left flat surface of the model.
2. Click Create Sketch.
3. Choose the Rectangle tool and draw a small square.
4. Enter the square's dimensions using the drawing as a reference.
5. Position the square correctly on the upper surface.
6. <img width="640" height="588" alt="Screenshot 2026-10-16 220801" src="https://github.com/user-attachments/assets/01df2236-29e7-4523-9f37-f6997966a525" />

7. Click Finish Sketch.
8. Select the square profile and click Extrude it
9. Select Join and click OK.
10. <img width="448" height="642" alt="Screenshot 2026-11-25 233000" src="https://github.com/user-attachments/assets/75adc62e-c500-497e-8967-3df92b9bf727" />

Step 9: Modify and Refine the Model
1. Inspect the complete model to identify sharp edges or features that require modification.
2. Use the Fillet tool if rounded edges are indicated in the drawing.
3. Use the Chamfer tool if any edges require bevelled surfaces.
4. Use Press Pull or other suitable tools to correct the dimensions or positions of features.
5. Check that the cylinder, inclined surface, circular projection, and square projection are
correctly connected to the main body.
6. Remove any unwanted sketch geometry or unnecessary features.
7. Verify that the final solid model resembles the given isometric drawing.
Step 10: Inspect the 3D Model
1. Click the Home View icon to display the model in an isometric orientation.
2. Use the ViewCube to rotate the model and inspect it from the front, top, and side views.
3. Check the overall dimensions and the positions of all features.
4. Confirm that the large cylinder has the correct diameter of Ø50 mm.
5. Confirm that the raised circular feature has the correct diameter of Ø20 mm.
6. Check the 45° inclined surface and the overall proportions of the component.
7. Correct any errors using the sketch and feature-editing tools.
8. <img width="515" height="410" alt="Screenshot 2026-12-04 214025" src="https://github.com/user-attachments/assets/ad60b1a6-484c-48bf-a201-51648ca994b4" />

10. Step 11: Save and Export the Model
1. Click Save to save the completed design.
2. Enter an appropriate file name and select the project location.
3. Confirm that the design is saved successfully.
4. If required, use File → Export to export the model in a suitable format, such as STEP or
STL.
5. If a drawing sheet is required, create a drawing from the model and include the
necessary views and dimensions.
6. Capture an isometric screenshot of the finished model for the experiment record.

OUTPUT:
<img width="576" height="517" alt="Screenshot 2026-12-03 154518" src="https://github.com/user-attachments/assets/285e2c6a-f359-48e5-aaeb-58868302566e" />
<img width="1018" height="727" alt="Screenshot 2026-10-16 222231" src="https://github.com/user-attachments/assets/3b2203b4-aace-4973-91bf-216eaa59db96" />


 

## RESULT: 
Thus, the 3D model is created from given isometric drawing.
 
