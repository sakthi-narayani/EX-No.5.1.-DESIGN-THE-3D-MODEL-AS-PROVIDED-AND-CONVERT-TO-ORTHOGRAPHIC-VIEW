# EX No.5.1.DESIGN THE 3D MODEL AS PROVIDED AND CONVERT TO ORTHOGRAPHIC VIEW
## DATE: 13/11/2026
## AIM: 
To create orthographic view of given 3D model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:

1. Open Autodesk Fusion 360, save a new design named exp 5.1, and make sure the Design
workspace is active under the Solid tab. Click Create Sketch and select the XY (Top) plane. Use
the Slot > Center to Center Slot tool to draw a horizontal slot. Apply the Sketch Dimension tool to
set the center-to-center distance to 100 mm, and then dimension the slot width as Ø75 mm. Click
Finish Sketch.


<img width="525" height="606" alt="image" src="https://github.com/user-attachments/assets/1010ba7c-214d-43d0-b339-40c969ac3636" />


2. Go to Create > Extrude and select the slot profile of Sketch1. Enter a Distance of 15 mm, set
Direction to One Side, and set Operation to New Body. Click OK. The Measure tool in the Inspect
menu confirms the base thickness as 15.00 mm.


<img width="471" height="548" alt="image" src="https://github.com/user-attachments/assets/b1abbdd5-b048-451f-a34d-0a7eee891e82" />



3. Create a new sketch on the top face of the base plate. Draw a Center Diameter Circle of Ø55
mm at the origin. Draw circles of Ø24 mm on the left side and Ø10 mm inside the Ø55 mm circle
of the sketch, and place them along the horizontal axis. Use the Line tool to draw tangent lines
between the Ø24 circle and the Ø55 circle.


<img width="543" height="420" alt="image" src="https://github.com/user-attachments/assets/80c7727d-f9f9-456b-9d6a-4ca79f850df9" />


4. Apply the Tangent constraint at each joint.

<img width="339" height="545" alt="image" src="https://github.com/user-attachments/assets/f0791f05-821a-4f70-bd44-97a05821c3a7" />


5. Use the Trim tool to remove the unwanted circle arcs so that a closed tapered profile remains.
Click Finish Sketch.

<img width="342" height="445" alt="image" src="https://github.com/user-attachments/assets/92047da7-fe68-4f54-a9e7-c6f2085897a2" />


6. Go to Create > Extrude, select the closed tapered profile of Sketch2, and extrude it by 55 mm
with Operation set to Join. Click OK. The Measure tool confirms the block height as 65.00 mm,
and the Ø24 mm end arc as one of the edges of the block.

7. Create a new sketch on the top plane of the base. Use the Center Diameter Circle tool to draw a
Ø55 mm circle at the origin. Draw Ø20 mm circles at the top along the vertical axis. Using the
mirror constraint, mirror the Ø20 mm circle on the other side. Draw tangent Lines between the
Ø20 circles and the Ø55 circle to form the pointed lug shape, then use the Trim tool to remove
the extra arcs. Click Finish Sketch.


<img width="319" height="516" alt="image" src="https://github.com/user-attachments/assets/6ac5f4e3-fd0b-4d3c-af11-3f1ea9fddbef" />
<img width="631" height="318" alt="image" src="https://github.com/user-attachments/assets/cc1baf27-8841-4a18-8dbe-de472c5ddfea" />


8. Go to Create > Extrude, select the lug profiles of Sketch3, and extrude the sketch to 25mm, and
Operation set to Join. This creates the two triangular side lugs above and below the base.

9. Create a new sketch on the top face of the upper block. Draw a Center Diameter Circle of Ø12
mm at the left and mirror it to the other side using vertical line as the mirror line.

10. Go to Create > Extrude and select both circles of Sketch4. Set Distance to -30 mm, set Direction
to One Side, and set Operation to Cut. Click OK. This produces the two vertical bolt holes
through the upper block.

11. Create a new sketch on the top face of the base plate. Using concentric circle constraint, draw a
pair of concentric circle, one Ø10 mm and one Ø20 mm at each location. Using the mirroring
constraint, mirror the concentric on all four corners using the veritical and horizontal lines as
mirror lines. Click Finish Sketch.



<img width="610" height="346" alt="image" src="https://github.com/user-attachments/assets/e61caab1-ff4e-4f92-a71d-3a46d52593b4" />


12. Go to Create > Extrude. Select the four annular (ring) profiles between Ø10 and Ø20 and set
Distance to -4 mm with Operation set to Cut, which creates the shallow spot-face recesses. Click
OK. Then select the four inner Ø10 mm profiles, set Distance to -15 mm with Operation set to
Cut, and click OK, which makes the through holes in the base plate.

13. Create a new sketch on the top face of the lugs. Draw a Center Diameter Circle of Ø10 mm at
the center of the top lug and mirror it on the bottom lung using the horizontal line as the mirror
line. Click Finish Sketch.

14. Go to Create > Extrude, select both Ø10 mm circles of Sketch6, set Distance to -25 mm, set
Direction to One Side, and set Operation to Cut. Click OK to create holes through both lugs.

15. Create a new sketch on the top face of the upper block. Use the Center Diameter Circle tool to
draw a Ø55 mm circle at the origin and apply the Sketch Dimension tool to fix its diameter. Click
Finish Sketch.


<img width="650" height="531" alt="image" src="https://github.com/user-attachments/assets/c4abfbf0-16e0-414e-9f26-128a5ab6e541" />


16. Go to Create > Extrude, select the Ø55 mm circle of Sketch7, set Distance to 10 mm, and set
Operation to Join. Click OK. This forms the raised circular boss on top of the block.

17. Create a new sketch on the top face of the boss. Draw concentric Center Diameter Circles of
Ø10 mm, Ø20 mm, Ø40 mm, and Ø46 mm at the origin. Apply the Sketch Dimension tool to
each circle. Using mid-point line constraint draw a 5mm on the Ø40 mm circle. Connect that line
to the Ø20 mm circle using 2 vertical lines which are 5mm apart. Trim the excess lines.


<img width="381" height="481" alt="image" src="https://github.com/user-attachments/assets/4d52a812-88c3-4bfb-8145-cb98b9c7e617" />



18. After trimming, use the circular pattern constraint and select the 2 vertical lines which are 5mm
apart as the objects and select the center of the concentric as the center point. Set the quantity
to 4.



<img width="340" height="552" alt="image" src="https://github.com/user-attachments/assets/e723e320-f630-44a7-bcc6-8c9c2f76451f" />

<img width="361" height="283" alt="image" src="https://github.com/user-attachments/assets/b81ac79b-83b5-40c8-8cfe-97fa5fdc44ca" />



19. Go to Create > Extrude, select the ten profiles created by the concentric circles of Sketch8, set
Distance to -80 mm, set Direction to One Side, and set Operation to Cut. Click OK. This
produces the stepped bore running through the full height of the housing.

20. Create a new sketch on a vertical plane through the block (the Front or Right plane). Use the
Line tool to draw triangular profiles that connect the top edge of the block to the base on each
side, forming the support ribs. Apply Coincident and Vertical constraints to the end points and
click Finish Sketch.


<img width="390" height="226" alt="image" src="https://github.com/user-attachments/assets/5fda37c3-cc4d-4420-9fbd-06aa1cedf410" />



21. Go to Create > Extrude and select the two triangular profiles of Sketch9. Set Direction to
Symmetric, Extent Type to Distance, and Distance to 4 mm, and set Operation to Join. Click OK.
This adds a 4 mm thick support rib on each side of the block.


<img width="238" height="360" alt="image" src="https://github.com/user-attachments/assets/1e113382-6e8b-4ba5-9d52-77739dee9e36" />



22. Make Sketch8 visible again and go to Create > Extrude. Select the four small diamond-shaped
profiles between the Ø20 and Ø40 circles, and the ring formed by Ø20 and Ø10 circles. Set
Direction to One Side, Distance to -35 mm, and Operation to Join, and click OK. This forms the
central hub that the cross ribs connect to.

23. Go to Create > Extrude and select the same four rib profiles and the ring. Set Distance to -15
mm, Direction to One Side, and Operation to Cut, and click OK. This trims the top of the cross
ribs so they sit below the top of the boss.

24. Go to Create > Extrude, select the four rib profiles once more, and set Distance to -20 mm with
Operation set to Cut. Click OK to finish shaping the cross ribs inside the bore.


25. Go to Modify > Chamfer and select the outer bottom edge of the base plate. Set Type to Equal
Distance, enter 2 mm, keep Tangent Chain checked, and set Corner Type to Chamfer. Click OK.


<img width="849" height="369" alt="image" src="https://github.com/user-attachments/assets/2f9408f2-3ffa-417e-8662-79b2ed25aab0" />



26. Go to Modify > Fillet and select all the sharp edges except the outer edge of the Ø55 mm circle
and the thick support rib on each side of the block. Set Type to Fillet, Radius Type to Constant,
enter a radius of 2 mm, and keep Tangent Chain checked with Corner Type set to Rolling Ball.
Click OK to round the sharp edges.


<img width="954" height="406" alt="image" src="https://github.com/user-attachments/assets/9f93234a-fa6e-4b73-a251-5407d55a60c1" />




27. Create a new sketch on the bottom face of the base plate. Use the Center Rectangle tool to
draw a rectangle at the origin, and apply the Sketch Dimension tool to set its width to 110 mm
and its height to 55 mm. Make sure the sketch status shows Constrained, then click Finish
Sketch.


<img width="480" height="404" alt="image" src="https://github.com/user-attachments/assets/e81d2c88-c990-4801-b8a6-6991c82028be" />



28. Go to Create > Extrude and select the rectangle profile, leaving the Ø40 mm bore circle out of
the selection. Set Distance to -3 mm, Direction to One Side, and Operation to Cut. Click OK.
This creates a shallow 3 mm recess on the underside of the base.

29. Use the ViewCube and Orbit tools to inspect the model from the top, bottom, and isometric
views. Confirm that the holes, counterbores, lugs, ribs, bore, chamfer, fillets, and underside
recess are positioned correctly. Finally, save the design using File > Save.

30. Select Drawing → From Design to generate the engineering drawing of the completed model.
Choose the required sheet settings and place the necessary orthographic views on the drawing
sheet.


<img width="504" height="568" alt="image" src="https://github.com/user-attachments/assets/91c36cbf-2feb-4e78-8ca5-b64768ba888c" />


31. Finally, save the completed 3D model and its engineering drawing using the appropriate file
name.


## RESULT:


<img width="483" height="480" alt="image" src="https://github.com/user-attachments/assets/1b93eb5a-8bda-44be-b358-37caab12837e" />



<img width="1006" height="710" alt="Screenshot 2026-12-02 at 8 02 27 PM" src="https://github.com/user-attachments/assets/1b27fac6-55f6-4d2c-8f67-4300d009246c" />



## OUTPUT
Thus, the given 3D model is converted into orthographic view.



