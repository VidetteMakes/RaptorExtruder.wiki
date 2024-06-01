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