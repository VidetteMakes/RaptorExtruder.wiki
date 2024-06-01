Welcome to the RaptorExtruder Design Documentation!

# Executive Summary
This pellet printing modification is designed to be open source, available to hobbyists for purchase and install. The pellet printer is able to bypass the manufacturing costs associated with filament printing, use flexible materials normally unsuitable for filament printing, and allow users to mix pellets for their own blends of printed material.

# Introduction
The goal of this project is to modify a stock Ender-3 3D printer to accept plastic pellets rather than filament and provide detailed documentation for hobbyists who want to replicate the design change.

# System Description
Our system is a modified Ender 3 3D V1 printer. It is modified to utilize plastic pellets as a printing material instead of plastic filament. This modification would make the 3D print more environmentally friendly and cheaper with use of pellets over processed filament rolls. The other main goal is to make this project and modification open source. This will provide repeatable instructions for hobbyists to modify their printers at home through following an assembly guide with steps, parts, and a time study. This design report aims to walk through our problem definition, system overview, virtual prototype, and finalized budget. Our team (The Vinyl Velociraptors) have been working on these four categories for the last 10 months and this document will be a compilation of the data and product we have made.

## Subsystem Description
The system begins with a hopper connected to the central mounting teapot via a corrugated tube. It is mounted atop the Ender 3 V2’s gantry.

The central mounting teapot houses the barrel, hotend, fans, extrusion screw, and the stepper motor that turns the extrusion screw. It is printed on the stock Ender 3 3D printer. This component also houses the barrel mounting system. There are two 3D printed barrel clamps which secure the barrel and allow for precise adjustment of it. These can be printed by the unmodified 3D printer. The part fan and barrel fan are also a part of this system and are crucial to keeping the system at the proper temperature.

The extrusion screw utilizes a logarithmic design to build pressure to push out plastic for printing. It is purchased from Xometry.

The barrel is a pipe that can be purchased from a hardware store. It is cut to size and press fit into the heater block using a vice.

The hot end contains the heat stock Ender 3 heat cartridge, chosen for its ease of implementation and compatibility with the existing Ender 3 heat cartridge and thermistor which are also utilized for our system. This heater block also contains a 0.6mm nozzle which can be purchased from Creality. The hotend and barrel subsystem is crucial for transforming pellets into molten material, ready for extrusion through the nozzle.

A extrusion screw bit, inserted into the hotend barrel, is driven by a stepper motor. This motor has a built in 5:1 gearbox and is connected to the extrusion screw bit through a coupler. The extrusion screw and geared stepper motor ensures a controlled and consistent feeding of pellets into the hotend barrel, contributing to the overall accuracy and reliability of the 3D printing process.

The system is seamlessly integrated with the Ender 3 V2's software, allowing users to control the pellet feeding process, temperature settings, and other parameters. Ender software integration ensures user-friendly control of the 3D printing process, making it accessible to experienced and novice users.

# Frequently Asked Questions (FAQ)
### What is the estimated cost of making this printer modification?
Assuming you don’t have access to a machine shop, the total comes out to be around $200

### Where can I buy plastic pellets?
Pellets can be purchased in bulk from online stores like [3DxTech](https://www.3dxtech.com/). We got our polypropylene (PP) pellets from [techkits.com](https://www.techkits.com/products/resin-ppnat/) because it was a much smaller quantity.

### How much does using pellets save compared to filament?
Pellets can be around 50% cheaper compared to filament.  Depends on the quality of the filament and the size of the pellet order.

### Does this work with new versions of the Ender 3D printer?
Theoretically yes, although the mounting holes may be different.  Nothing involved in the printing process is tied to the Ender-3 V1 specifically.

### How fast can this printer modification print?
We set it to print at 6.5mm/s for testing purposes, but likely could have printed faster.  A lot of the speed limitations came down to the extra weight of the modified extruder.

### What slicer software did you use to make the custom settings for the pellet printer?
Prusa Slicer is our slicer of choice, but it is by no means the only option.

# Design Problems and Solutions
* Partially melted plastic pellets leaking through the O-ring at the interface of the “teapot” and the barrel
  * Solution was to improve the installation of the O-ring and install a new/better teapot. O-ring no longer acts as a thermal bridge
* Teapot would become partially melted the longer the printer remained hot.
  * O-ring was installed better and no longer acts as a thermal bridge
  * An additional fan was added to provide convection cooling to the top of the barrel
* Pressure created by screw during operation would deform the bracket
  * Bracket was replaced with a 3D printed teapot to provide improved rigidity. 
* Screws that adjust the barrel position in the bracket do not provide adequate pressure to hold it in place.
  * Shallow blind holes can be drilled into the barrel to allow for better hold.

# Likely Problems while Assembling the Extruder
* Printer is beeping loudly
  * Thermistor is likely improperly installed or damaged.  Inspect the thermistor and reseat it.  If the printer continues to beep, ensure that none of the fans are blowing on it directly.  If none of these fixes the beeping, consider replacing the thermistor. Also consider adding Kapton Tape around the heat block for improved installation. Another option to insulate the barrel if the Kapton Tape is not sufficient is the use of fiberglass insulation, like that from exhaust wrap.
* 3D prints are messy
  * Ensure you are using the provided print configurations.
* 3D prints won’t stick to the bed
  * Ensure your bed is hot enough for your choice of plastic.
  * Clean the bed using isopropyl alcohol to ensure there is no plastic residue. 
  * If using Polypropylene, ensure that the bed is covered in packing tape, and that the bed heat is upwards of 80 degrees celsius.  
* Packing tape is lifting off of the bed
  * While still printing, tape down the lifting sections with more packing tape
