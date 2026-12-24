### Carbide Motion Program Preview

## Carbide Motion “Stock Size” vs “Program Size” within Carbide Motion program preview.

There are two design programs we are somewhat familiar with 

Carbide 3D Create Core:
*  https://carbide3d.com/carbidecreate/download/

and

Vetric Vcarve Pro Makerspace Edition:
* https://www.vectric.com/products/makerspace/

Generally it does not matter which program you use as long as it generates a compatible g-code instructions as seen in the following:
 * (https://guides.carbide3d.com/faq/supported-gcodes/)


There are however some things to be aware of. Because Carbide Create is produced by the same company as Carbide Motion, the software that drives the actual cutter process, Carbide Create is a bit more seamless.

One place you will notice this is when you load the g-code file into Carbide Motion you are presented with the opportunity to preview the settings.
If the g-code was created by Carbide Create the program preview page is titled **“Stock Size”** as it  reflects the physical material defined in the g-code file.

Vcarve generated g-code does not  provide the needed Stock Size information within the generated file.  Thus the program preview page is titled **“Program Size”** which reflects the total bounding box of the router's actual toolpath movements.


Because Carbide Motion calculates Program Size by finding the extreme minimum and maximum coordinates in your G-code, the two numbers rarely match.

**Key Differences**

|  Metric  | What It Measures  | Why It Differs |
| ---  |--- | --- |
| Stock Size | The dimensions (X, Y, Z) of the physical workpiece entered during CAM Job Setup. | Often larger than the design itself to leave room for clamps or workholding. |
| Program Size | The exact travel envelope of the cutting tool from its lowest/leftmost move to its highest/rightmost move. | Usually smaller in X and Y (if you aren't cutting the entire board) and taller in Z. |

### Common Reasons for Mismatches
### Carbide Motion Program Preview

## Carbide Motion “Stock Size” vs “Program Size” within Carbide Motion program preview.

There are two design programs we are somewhat familiar with 

Carbide 3D Create Core:
*  https://carbide3d.com/carbidecreate/download/

and

Vetric Vcarve Pro Makerspace Edition:
* https://www.vectric.com/products/makerspace/

Generally it does not matter which program you use as long as it generates a compatible g-code instructions as seen in the following:
 * (https://guides.carbide3d.com/faq/supported-gcodes/)


There are however some things to be aware of. Because Carbide Create is produced by the same company as Carbide Motion, the software that drives the actual cutter process, Carbide Create is a bit more seamless.

One place you will notice this is when you load the g-code file into Carbide Motion you are presented with the opportunity to preview the settings.
If the g-code was created by Carbide Create the program preview page is titled **“Stock Size”** as it  reflects the physical material defined in the g-code file.

Vcarve generated g-code does not  provide the needed Stock Size information within the generated file.  Thus the program preview page is titled **“Program Size”** which reflects the total bounding box of the router's actual toolpath movements.


Because Carbide Motion calculates Program Size by finding the extreme minimum and maximum coordinates in your G-code, the two numbers rarely match.

**Key Differences**

|  Metric  | What It Measures  | Why It Differs |
| ---  |--- | --- |
| Stock Size | The dimensions (X, Y, Z) of the physical workpiece entered during CAM Job Setup. | Often larger than the design itself to leave room for clamps or work holding. |
| Program Size | The exact travel envelope of the cutting tool from its lowest/leftmost move to its highest/rightmost move. | Usually smaller in X and Y (if you aren't cutting the entire board) and taller in Z. |

### Common Reasons for Mismatches

### Tall Z Program Size.
 Program Size in the Z-axis adds your deepest cut plus your safety retract height above the stock. For example, a 0.5" deep pocket with a 0.6" retract height will show a Z Program Size of 1.1", even if your stock is only 0.75" thick.
In other words the Z-axis total travel distance, not how deep the actual cut within the project board.

In Vcarve:
* the retract height is set by selecting the ToolPaths tab, then within the Material Setup section selecting the “Set” button, the retract height is set in the “Rapid Z Gaps Above Material” field.

In Carbide Create:
* it is set in “Retract Height” In the “Job Setup” dialog.

Regardless if Carbide Create or Vcarve created the g-code we can expect the Z-axis to be the same if the model Cut Depth and retraction  definitions are identical with the two design packages. Not so for the other dimensions.

### Smaller X/Y Program Size.
 If you put a small logo in the center of a 12" × 12" board, the Stock Size is 12" × 12",

 but the Program Size will only reflect the outer edges of the logo's toolpaths.

### Bounds Checking Warnings. 
If Carbide Motion warns that your Program Size exceeds your machine's limits or cuts too deep, 
* double-check that your Zero Height (Top vs. Bottom) in Carbide Motion matches what you selected in Carbide Create, Vcarve or design tool of choice.

# **Need example from both Vcarve and Create along with motion screen shots**




### Tall Z Program Size.
 Program Size in the Z-axis adds your deepest cut plus your safety retract height above the stock. For example, a 0.5" deep pocket with a 0.6" retract height will show a Z Program Size of 1.1", even if your stock is only 0.75" thick.
In other words the Z-axis total travel distance, not how deep the actual cut within the project board.

In Vcarve:
* the retract height is set by selecting the ToolPaths tab, then within the Material Setup section selecting the “Set” button, the retract height is set in the “Rapid Z Gaps Above Material” field.

In Carbide Create:
* it is set in “Retract Height” In the “Job Setup” dialog.

Regardless if Carbide Create or Vcarve created the g-code we can expect the Z-axis to be the same if the model Cut Depth and retraction  definitions are identical with the two design packages. Not so for the other dimensions.

### Smaller X/Y Program Size.
 If you put a small logo in the center of a 12" × 12" board, the Stock Size is 12" × 12",

 but the Program Size will only reflect the outer edges of the logo's toolpaths.

### Bounds Checking Warnings. 
If Carbide Motion warns that your Program Size exceeds your machine's limits or cuts too deep, 
* double-check that your Zero Height (Top vs. Bottom) in Carbide Motion matches what you selected in Carbide Create, Vcarve or design tool of choice.

# **Need example from both Vcarve and Create along with motion screen shots**



