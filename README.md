<img width="1920" height="1080" alt="Screenshot (34)" src="https://github.com/user-attachments/assets/894fdd86-7a27-4906-9006-d69a3a51dd9f" /># EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE:19-11-2026

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:

1. Create Base Plate: Start a new sketch on the top plane,draw the mounting base profile with the required holes and pins, and use the Extrude tool to give it thickness.
2. Generate Spur Gears: Navigate to Utilities > Add-Ins > Scripts and Add-Ins, run the SpurGear script, and create two identical meshing spur gears with matching module and tooth counts.
3. Model Primary Link Arms: Create two new sketches for the blue primary drive links (one straight, one angled/ curved), add mounting holes at both ends, and extrude
them to the required thickness.
4. Model Secondary Link Arms: Sketch and extrude the two identical green parallel linkage arms with pin holes at each end to maintain parallel jaw movement.
5. Create Gripper Jaws: Sketch the two red gripper jaw profiles with mounting holes at the base and extrude them as separate components.
6. Convert Bodies to Components: Right-click each extruded body in the Browser tree and select Create Components from Bodies so they can be assembled with joints.
7. Ground the Base Plate: Right-click the base plate component in the Browser and select Ground to fix its position in 3D space.
8. Assemble Gears to Base: Use the Joint tool (J) with Revolute motion to attach the centers of both spur gears onto the two main mounting pins of the base plate.
9. Add Motion Link Between Gears: Go to Assemble > Motion Link, select the two gear revolute joints, and set the angle ratio (e.g., 360° and -360°) so they rotate in opposite directions.
10. Attach Primary and Secondary Links: Apply Revolute Joints to connect the blue primary links to the gears/base pins and the green secondary links to the outer base pins.
11. Connect the Gripper Jaws: Use Revolute Joints to attach the pivot holes of the red gripper jaws to the free ends of both the blue and green linkage arms, completing the four-bar parallel mechanism.
12. Apply Appearances and Test Motion: Open Modify > Appearance (A) to assign distinct colors to each component, then drag one of the gears or jaws to verify
smooth opening and closing motion.

## OUTPUT:

<img width="1920" height="1080" alt="Screenshot (34)" src="https://github.com/user-attachments/assets/8d726e01-e245-4173-ae57-6b8d37f4a029" />

## SKETCH:

<img width="1241" height="848" alt="image_8a73b971" src="https://github.com/user-attachments/assets/cf551a41-2a53-4c62-bd77-fd527f59ad7b" />


## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
