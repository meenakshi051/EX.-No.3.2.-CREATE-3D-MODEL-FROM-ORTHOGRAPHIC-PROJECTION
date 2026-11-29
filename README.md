# EX No.3.2. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION

## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
1. Open Fusion 360, select New Design and click Create Sketch.

<img width="226" height="681" alt="Screenshot 2026-11-16 210606" src="https://github.com/user-attachments/assets/a5d30aa5-17c9-4e2d-9d12-692c9784c6dd" />

2. Select the TOP (XY) plane as the sketch plane.
3. Select Slot → Center to Center Slot, click the origin as the slot centre and draw a slot with 300 mm distance between the end centres and 120 mm width (R60 ends

<img width="272" height="468" alt="Screenshot 2026-11-16 205651" src="https://github.com/user-attachments/assets/fbb0d391-8c07-41ae-9683-71384298cc88" />

4. Select Circle → Center Diameter Circle and draw a Ø40 mm hole at the centre of each round end. Apply the Concentric constraint between each hole and its arc.

<img width="232" height="400" alt="Screenshot 2026-11-16 205709" src="https://github.com/user-attachments/assets/c099951c-4e02-412d-a649-5fb7a7891cfd" />

5. Use Sketch Dimension (D) to fix 300, 120 and Ø40 until all lines turn black, then click Finish Sketch.

<img width="180" height="140" alt="Screenshot 2026-11-16 205718" src="https://github.com/user-attachments/assets/acdc76e3-966b-4166-a37a-d79dff930934" />

6. Select Extrude, pick the slot profile (holes stay empty), type 30 mm and press Enter to form the base flange plate.
7.  Create a new sketch on the Front (XZ) plane.
8. Draw a Ø220 mm circle at the origin and a horizontal Line along the X axis through its diameter.
9.Use Trim (T) to remove the lower half of the circle, leaving a semicircle of R110 sitting on the base line. Click Finish Sketch.

<img width="212" height="267" alt="Screenshot 2026-11-16 205701" src="https://github.com/user-attachments/assets/73a66715-7eb4-44f2-b946-543ac0119b9d" />

10. Select Extrude, pick the semicircle, choose the Symmetric option and enter 150 mm (75 mm each side) to form the arch.
11. Create a new sketch on the Front (XZ) plane and draw a Center Rectangle 120 mm wide x 60 mm high sitting on the base line, centred on the origin. Click Finish Sketch.
12. Select Extrude, pick the rectangle, set Operation: Cut and extent All (both directions) to cut the tunnel through the arch and the plate.
13. Create a new sketch on the TOP (XY) plane and draw a Ø20 mm circle at the origin. Click Finish Sketch.
14. Select Extrude, pick the Ø20 circle, set Operation: Cut and extrude 110 mm upward to make the hole through the top of the arch.

<img width="226" height="681" alt="Screenshot 2026-11-16 210606" src="https://github.com/user-attachments/assets/d4c96e28-f6b0-47e6-b011-09064d0b5d50" />

15. Use Inspect → Measure to check 300, 150, 120, 110, 100, 30, Ø40 and Ø20 against the given projection.
16.  Rotate to the isometric view, compare with the given drawing and save the model.
17.   Go to File → New Drawing → From Design. Set Standard: ISO, Units: mm, Sheet: A3 and a suitable scale (e.g. 1:5), then click OK.
18.   Place the Base View (Front), then add the Top, Right and Isometric views.
19.  Add dimensions, centre marks and centrelines using the Dimension and Center Mark tools.

20.Fill in the title block (name, date, experiment number) and export the drawing as PDF.

## INPUT:

<img width="1013" height="728" alt="Screenshot 2026-11-17 065637" src="https://github.com/user-attachments/assets/4a9a5351-997b-4d60-bffd-8f674190db8a" />


## OUTPUT:

<img width="915" height="616" alt="Screenshot 2026-11-17 065611" src="https://github.com/user-attachments/assets/65db72de-143b-49a5-a120-61303e085556" />


## RESULT:
Thus, 3D model is created from orthographic projection.



