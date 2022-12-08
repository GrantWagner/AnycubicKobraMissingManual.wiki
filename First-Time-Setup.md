# Setting up Cura
Cura is a software tool that takes models, and "slices" them into machine instructions. It can be downloaded from [here.](https://ultimaker.com/software/ultimaker-cura). When you first set it up, you will need to give it the settings for your printer. Do not assume that any existing profile is sufficient. Here are my settings:

![Cura Settings](https://user-images.githubusercontent.com/9039996/206342830-89655c8a-f825-447e-b959-db90c4464ae5.png)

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


    M104 S0 ; extruder heater off
    M140 S0 ; bed heater off
    ;Retract the filament
    G92 E1
    G1 E-1 F300

    G28 X0  ; home x axis
    G1 Y200 ; extend bed forward
    M84 ; program done`

# Adjust the auto leveling sensor

# Manually alter z axis

# Manually level bed

