# EX No.4.1. CUT SECTION OF SOLIDS
## DATE:

## AIM
To create the solid model from given drawing and section the solid model

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3.16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
Open Fusion 360, start a new design.
<img width="1407" height="783" alt="Screenshot 2026-12-08 063035" src="https://github.com/user-attachments/assets/6ad5a8e9-37c9-421a-b0f5-31a724c02a74" />

Flange: Click Create Sketch on the top plane (XY).
<img width="331" height="687" alt="Screenshot 2026-12-08 062901" src="https://github.com/user-attachments/assets/a496057a-2277-4458-95f6-d9a91eb99b97" />

Draw two R15 circles with centers 70 apart on a horizontal line through the origin.
Add the flange outline joining them, tangent to the Ø50 boss circle, as in the top view.
Finish Sketch, then extrude by 10.
<img width="311" height="342" alt="Screenshot 2026-12-08 063221" src="https://github.com/user-attachments/assets/203447d5-8c3a-4db4-8557-6c57a3ffbded" />

Boss: Make a sketch on the top face of the flange. Draw a Ø50 circle at the origin and extrude it upward until the total height is 28 (so 18 more).
Mounting holes: Make a sketch on the flange top, draw a Ø12 circle at each R15 center, and extrude them as a Cut through all.
Center hole: Make a sketch on the top of the boss and draw a Ø20 circle at the origin. Extrude it as a Cut through all.
Counterbore: Draw a Ø30 circle at the origin on the top of the boss and cut it 6 deep. (Or use Create > Hole and pick the counterbore type.)
<img width="680" height="602" alt="Screenshot 2026-11-30 215005" src="https://github.com/user-attachments/assets/40012939-3d78-4d86-9f15-e6c793bfbfbb" />

Side hole: Make a sketch on the side face of the boss.
Draw a Ø6 circle on the center line, 12 above the base.
<img width="311" height="342" alt="Screenshot 2026-12-08 063221" src="https://github.com/user-attachments/assets/e199cc07-8a8d-43e2-b6e0-1be05dfed878" />

Cut it through into the center bore.
Add the Ø12 counterbore (?) as the drawing shows.
Use Inspect > Measure to check 70, 15, 28, 10, Ø50, Ø30, Ø20, Ø12 and Ø6.
<img width="1065" height="470" alt="Screenshot 2026-11-30 215109" src="https://github.com/user-attachments/assets/38c94e05-3ec9-4860-b86d-3a7f252dee65" />

Cut section: Go to Inspect > Section Analysis, choose the plane through the center (the front plane), and set the offset to 0. This shows the half-section like the hatched view in the drawing.
For a section drawing instead, go to File > New Drawing > From Design (ISO standard, A3, scale 1:1). Place the front view, then use Section View and draw the cut line through the center of the boss. Add the dimensions and center lines.
## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198825351-b514a4e7-06af-4ee0-8197-e8267749f8a8.png)

## OUTPUT:
<img width="1920" height="1080" alt="Screenshot (47)" src="https://github.com/user-attachments/assets/19d1c1fe-e6d1-49b1-b669-6b225afbf3c0" />

## RESULT:

Thus, the cut section for solid model is created.

