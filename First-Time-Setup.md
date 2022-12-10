# Setting up Cura
Cura is a software tool that takes models, and "slices" them into machine instructions. It can be downloaded from [here](https://ultimaker.com/software/ultimaker-cura). When you first set it up, you will need to give it the settings for your printer. Do not assume that any existing profile is sufficient. Here are my settings:

![Cura Settings](https://user-images.githubusercontent.com/9039996/206342830-89655c8a-f825-447e-b959-db90c4464ae5.png)

```G-code
; AnyCubic Kobra Custom Start G-code
M140 S{material_bed_temperature_layer_0}; Heat bed
M104 S{material_print_temperature_layer_0}; Heat extruder
G92 E0 ; Reset Extruder
G28 ; Home all axes
M420 S1 ; Important! Enable Bed Levelling Mesh
M190 S{material_bed_temperature_layer_0}; Wait for bed to get up to temperature
M109 S{material_print_temperature_layer_0}; Wait for extruder to get up to temperature

G1 Z2.0 F3000 ; Move Z Axis up little to prevent scratching of Heat Bed
G1 X0.1 Y20 Z0.3 F5000.0 ; Move to start position
G1 X0.1 Y200.0 Z0.3 F1500.0 E15 ; Draw the first line
G1 X0.4 Y200.0 Z0.3 F5000.0 ; Move to side a little
G1 X0.4 Y20 Z0.3 F1500.0 E30 ; Draw the second line
G92 E0 ; Reset Extruder
G1 Z2.0 F3000 ; Move Z Axis up little to prevent scratching of Heat Bed
G1 X5 Y20 Z0.3 F5000.0 ; Move over to prevent blob squish
;End of Custom Start Code
```

```G-code
;Start of Custom End Code
M104 S0 ; extruder heater off
M140 S0 ; bed heater off
;Retract the filament
G92 E1
G1 E-1 F300

G28 X0  ; home x axis
G1 Y200 F5000.0; extend bed forward
M84 ; program done
;End of Custom End Code
```

# Adjust the auto leveling sensor
Most likely, the auto leveling bed sensor is out of alignment on your new printer, and can contribute to bed levelling problems. Here is how to align it properly. Special thanks for [this youtube video](https://www.youtube.com/watch?v=voCUjiQ1tzQ) for this information.
1. Follow the instructions that came with the printer to make sure all escentric wheels on the gantry are snug.
2. Using the manual controls, home, raise the z slightly, then move the extruder to the center of the bed.
3. The video mentions a tool (a small green plastic piece), which doesn't seem to be included anymore. This STL file was included in the video, which suggested that the proper gap is 2.5mm.
4. Put a sheet of printer paper on the bed. Turn off the motors in the control panel and spin the z screw by hand. Bring it down until the paper no longer moves completely freely. Bring it back up until the paper does move freely again, and bring it back down until the paper is snug.
5. Find a 2.5mm spacer, and put it under the sensor. This happens to be about the same thickness as the stamped metal wrenches that came with the printer.
6. Loosen (but do not remove) the small hex screw on the left of the print head, and the sensor can move vertically freely. Let it rest on the spacer, and then tighten. ![Adjusting the leveling sensor height](https://user-images.githubusercontent.com/9039996/206351696-6c890157-2b30-4f5c-9d10-f9f1fe0f67cf.jpg)
7. Run the auto leveling program.

# Manually Set the Z Axis
1. Load [this file](https://github.com/GrantWagner/AnycubicKobraMissingManual/blob/main/Leveling%20Test.stl) into Cura, slice it, and save the gcode to disk on your microsd card.
2. If not already done, load filament into your printer.
2. Insert card into printer, and attempt to print.
3. While it is actively printing, alter the Z offset on the main screen, until the print looks even, at least in the center pad. Let the print finish, bed cool, and remove the pieces. Repeat until you have a good result. Note that even though the center is even and smooth, the edges may not be. For example, I ended up at about -1.1mm ![Test Print](https://user-images.githubusercontent.com/9039996/206352683-fc031e8b-0621-4121-8443-d8e98aa91c4c.jpg)
4. If the edges are still looking either thin (right side in that photo) or globby (left side), then follow the steps to manually level the bed below.

# Manually level bed
These steps will fill in where the auto leveling fails. Make sure you have manually set the Z Axis above, and at least the center of your bed is reasonable dialed in.
1. [Load slice and print] one or two copies of these single layer washers.(https://github.com/GrantWagner/AnycubicKobraMissingManual/blob/main/Single%20Layer%20Bed%20Washers.stl)
2. Remove the PEI print surface from the bed by simply pulling up.
3. Using a hex wrench, Loosen the 4 screws holding the plate on the frame. Be careful as there are spacers between the bed and frame, and you don't want to lose them. ![Removing the bed](https://user-images.githubusercontent.com/9039996/206359884-01ae5e39-62b1-40c4-b749-33efe8dd46c9.jpg)
4. In the low corner, completely remove the screw. Add a printed washer between the spacer and the bottom frame. It's important than the washers are against the bracket, and not the heated build plate. ![Adding washers](https://user-images.githubusercontent.com/9039996/206359967-14d477f3-bb38-4bfb-88f8-149767de81f2.jpg)
    * First I tried to use the screw threaded from the bottom as an alignment pin. This helped a little, but was still a little wonky.
    * Second, I used toothpicks. It was a little easier, but still difficult.
    * Finally I just positioned each a single washer at a time with tweezers, and that was pretty easy.
5. Return the missing screw, Tighten all screws.
6. Follow the instructions on setting the Z Axis above again. You'll most likely need to raise the Z value a little.  Repeat these steps as necessary, adding washers to low corners or removing them from high corners until all the squares in the leveling test print are uniform.
![Much Better](https://user-images.githubusercontent.com/9039996/206363021-dc3d16cd-194c-412f-bc16-558ed891d8a8.jpg)
![After 4 passes](https://user-images.githubusercontent.com/9039996/206871271-870336fe-6b57-427f-8179-96cf1ae61b9e.jpg)

My final settings:

| left side | right side |
| --------- | ---------- |
| 3 washers | 1 washer   | 
| 5 washers | 2 washers  |

Z offset: -0.92


