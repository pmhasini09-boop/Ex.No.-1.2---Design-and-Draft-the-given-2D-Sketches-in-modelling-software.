# Ex.No.-1.2-Design and Draft the given 2D Sketches in modelling software.

## Name: Hasini P
## Ref.no. : 26018235
## Date: 06/11/2026

## AIM
 To sketch the given drawing with dimensions using fusion 360 tool.
 
## REQUIREMENTS
 1. Autodesk fusion 360
 2. Windows 10
 3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
 4. 2.5 Mbps or faster download; 500 Kbps or faster upload 
 
 ## PROCEDURE

### Set up the sketch

1. Open Fusion 360 and start a new design.
2. Click Create Sketch and select the Top (XY) plane.
3. Make sure units are mm.
4. Press L for the Line tool and draw a horizontal and a vertical line through the origin.
5. Select both lines and turn them into Construction lines (press X).

<img width="617" height="617" alt="EDM (2)" src="https://github.com/user-attachments/assets/3ee899c5-edfd-44d1-bae2-76fc72729e7b" />


### Mark all the centre points

1. Measure from the origin (0,0):
2. Left and right circles: (-70, 0) and (70, 0).
3. Top circles: (-50, 60) and (50, 60).
4. Bottom circles: (-50, -60) and (50, -60).
5. Press C for the Circle tool and place each centre point, then fix it with the Sketch Dimension tool (D).
6. Use the Symmetry or Equal constraint so the left and right sides match.

<img width="1051" height="602" alt="EDM" src="https://github.com/user-attachments/assets/dc224aa9-ab71-4dd9-b5f7-811e8284bd20" />

###  Draw the centre circles

1. Fusion shows diameter, so double the radius.
2. Centre hole: R16 = Ø32.
3. Inner slot circle: R21 = Ø42.
4. Outer slot circle: R32 = Ø64.
5. Big outer ring: R40 = Ø80.
All four circles share the origin as their centre.

<img width="472" height="432" alt="edm (3)" src="https://github.com/user-attachments/assets/f16d79b0-d8a1-482e-a637-43546ed46581" />

### Draw one side, then mirror the holes

1. Draw only the top-left corner holes and outer circles: R15 (Ø30) hole and R21 (Ø42) outer circle at (-50, 60). Also draw the left side holes: R15 (Ø30) and R20 (Ø40) at (-70, 0).
2. Open Create > Mirror in the sketch toolbar.
3. Click the Objects box and select the top-left circles and the left side circles. Use a window selection (drag a box) to pick them all together.
4. Click the Mirror Line box and select the horizontal construction line. This creates the bottom-left circles.
5. Click OK.

<img width="725" height="510" alt="edm (4)" src="https://github.com/user-attachments/assets/476f293e-1db6-4fe4-9a75-4658e29277b8" />

###  Draw the tangent lines on one side, then mirror them

1. On the left half only, use the Line tool to draw the tangent line from the top-left R21 circle to the left R20 circle.
2. Draw the second tangent line from the left R20 circle to the bottom-left R21 circle.
3. Apply the Tangent constraint to both lines at each circle.
4. Open Create > Mirror. In Objects, select the two tangent lines you drew, then in Mirror Line, select the vertical construction line. Click OK.
5. Check that the right side lines touch the right circles smoothly.

###  Add the R20 concave arcs

1. Use the Sketch Fillet tool (press F in the sketch menu).
2. Click the top-left R21 circle, then the big R40 ring. Enter radius 20.
3. Do the same for the top-right circle, then both bottom circles.
4. Check that each arc curves inward (concave), as in your drawing.
5. Trim extra arcs with the Trim tool (T).

### Make the six slots in the centre

1. Draw two construction lines through the origin at 30° from the horizontal, forming the six spokes with the vertical line.
2. Offset each spoke line by 3 mm on each side to get a 6 mm wide rib.
3. Use Trim to remove the circle sections that fall inside the ribs.
4. This leaves six curved slots between R21 and R32.
5. Check the drawing again: the R21 label near the lower-left slot is hard to read, so confirm which boundary it belongs to.

### Finish and extrude

1. Click Finish Sketch. All profiles should be fully black (fully constrained).
2. Select the Extrude tool (E).
3. Click the main body profile and the centre ring. Don't select the holes or slots.
4. Enter the thickness (for example 10 mm) and click OK.
5. Rotate the model to check that all holes and slots are clear.

<img width="157" height="92" alt="edm4" src="https://github.com/user-attachments/assets/9d18348a-1163-4948-9a4b-d73274f6560e" />

## SKETCH
 ![image](https://user-images.githubusercontent.com/113594316/198233336-dd9f5c19-481b-486a-928a-99c32a732f89.png)

 ## OUTPUT

 <img width="1917" height="1012" alt="edm-ex2" src="https://github.com/user-attachments/assets/2d5bbcf8-8557-4bf6-a7e4-c84ed285da95" />

 <img width="1026" height="728" alt="edm-ex1 2d2" src="https://github.com/user-attachments/assets/02187fd5-a9a4-4bb3-bff9-94ab9d575d3b" />

  ## RESULT
 
 Thus the given sketch is drawn and drafted using fusion 360 tool.
