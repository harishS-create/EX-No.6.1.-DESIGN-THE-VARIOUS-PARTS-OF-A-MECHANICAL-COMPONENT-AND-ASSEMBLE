# EX-No.6.1. DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE

## DATE:07/12/2026

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:
STEP 1: Identifying the Given Model & Creating Individual Parts
Examine the engineering drawings of all individual mechanical components—Base Plate, Gear Linkage, Secondary Linkage, and Finger—noting all dimensions, hole diameters, slot widths, and thicknesses.

Open Autodesk Fusion 360 (Ctrl + N), sketch and extrude each part individually in separate design files using Create Sketch, Extrude, Fillet, and Hole/Cut operations, and save each component into your project folder.

Start a New Design (Ctrl + N) for the main assembly and save it immediately (e.g., EX-No-6.1-Assembly) so external components can be inserted using a bottom-up assembly approach.

STEP 2: Importing the Components into the Assembly Workspace
Open the Data Panel (grid icon in the top-left corner) or go to Insert > Insert Derive / Insert into Current Design on the top toolbar.

Import all required individual parts into the assembly project one by one:

Base Plate

Gear Linkage

Secondary Linkage

Finger

Confirm each imported part appears as a separate component in the Browser tree on the left.

STEP 3: Positioning and Grounding the Base Component on the X-Y Plane
Place the Base Plate onto the X-Y plane at the origin so it serves as the stationary foundation for the assembly.

Right-click the Base Plate component in the Browser tree and select Ground (a pin icon will appear) so the base remains fixed while other parts are aligned and assembled onto it.

STEP 4: Aligning the Gear Linkage onto the Base Plate
Go to Modify > Align on the toolbar to position the imported Gear Linkage into its respective mounting slot/pivot on the Base Plate.

In the Align dialog box:

Select the From coordinate/snap point (center face or axis) on the Gear Linkage.

Select the corresponding To coordinate/snap point on the Base Plate slot.

If the component appears upside down or reversed, click the Flip button in the Align dialog box to orient the Gear Linkage to the desired position, then click OK.

Apply an Assemble > Joint (such as a Revolute or Rigid joint) if rotational motion or permanent locking is required at the pivot pin.

STEP 5: Aligning the Remaining Components (Secondary Linkage & Finger)
Repeat the Modify > Align procedure to position the Secondary Linkage and Finger components onto their respective mounting slots and pin holes on the Base Plate and Gear Linkage.

Use the Flip option whenever necessary to ensure proper orientation and flush alignment between mating faces.

Fine Adjustment (if needed): If any component does not sit flush or slightly interferes inside its slot, select Modify > Move/Copy (M), adjust the pivot if needed, and translate or rotate the part accurately into place.

STEP 6: Converting the Assembled Model into an Orthographic View
Save the completed assembly (Ctrl + S).

Click the Workspace Switcher in the top-left corner and select Drawing > From Design.

Choose Full Assembly, select the drawing standard (ISO or ASME), set Units to mm, choose the sheet size (A3 or A4), and click OK.

Place the Base (Front) View on the drawing sheet, then use Projected View to generate the Top View, Side View, and Isometric View to complete the orthographic projection.

### Note: 
If the components do not fit properly into the slots, it can be moved into the slot using the Move option.

## INPUT: 

#### LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413513-8fa5b9db-0546-49d0-ad4c-230b22984d3c.png)

#### BASE PLATE  
![image](https://user-images.githubusercontent.com/113594316/199413545-3b2fd515-6e27-4d28-9da3-c9ce20cb2a42.png)

#### GEAR LINKAGE
![image](https://user-images.githubusercontent.com/113594316/199413566-05708531-fc78-44c9-ab98-4f8a9066d318.png)

#### FINGER
![image](https://user-images.githubusercontent.com/113594316/199413594-5de9578e-5800-4e69-8c76-6a5749e31805.png)

#### ASSEMBLED VIEW
![image](https://user-images.githubusercontent.com/113594316/199413636-df0a61ce-964f-490d-9a16-e5986ebbf403.png)

## OUTPUT:
<img width="1018" height="705" alt="6 1" src="https://github.com/user-attachments/assets/aac36d55-0177-4143-96fd-962f86a67c26" />


## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
