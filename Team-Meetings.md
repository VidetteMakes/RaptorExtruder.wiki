# 2023-09-11
Meeting with Adam
 1. Update
 2. Is there a large desire to go directly from pellets to a printed part?
 3. General advantages of extruding with pellets:
    1. Lower cost of operation
    2. Mixing and matching pellets for new blends
    3. Instead of a polyjet, what about a polyblend? 
 4. Advantages of directly extruding pellets
    1. Improved material properties
 5. Making our own filament:
    1. Can interface with any printer
    2. Lighter print head (bowden is lighter than direct drive because the extruder motor is on the frame)
    3. Controlling the diameter can be difficult
 6. Last team to use pellets to filament made a module 6 feet long, system was really big
    a. PID loop
    b. Temp, thickness,
    c. Existing pid controller, have tuning option
    d. Prof. Sestito was brainstorming with Adam! Take machine that did spooling and do a PID controller, rejected because CS heavy

Adam is interested in simulating being a manager.

Assume user is competent enough to build the Ender 3 from the instructions.

# 2023-09-18
 * Unknown bracket geometry of Ender series is holding up the purchase of the printer
 * Logarithmic spiral geometry, google conversations
 * Research tree
 * Daniel talked with his dad, learned they use name brand pellets
 * Mikey playing golf, get samples?
 * Call creality to figure out
 * Purchase by october 1
 * Sent email to creality asking about brackets

# 2023-09-25
Pellet Printer Team and Customer Meeting.  Attendance: Mikey, Blake, Ethan, Timothy, Kay, Daniel, Adam.
* Adam showed us the previous senior design group’s filament making machine
  * We had considered turning pellets into filament as a solution to our project so he said he’d bring it.
* Gave Adam a recap of our project progress
  * Logarithmic screw that allows for retractions.
  * Off-the-shelf hotend that we found that might fit a screw inside.
  * Could also modify a more basic nipple.
* 3D printer farm that Adam has found.
  * Adam is getting us connections.
  * [TH3D studios](https://www.th3dstudio.com/about-us/) founded by Tim Hoogland
* Casey Kerrigan’s pellet printer
  * Adam suggests that we reach out to her, we aren’t a competitor after all. 
* RobotDigg logarithmic screws are fairly cheap and were used by the previous senior design project that melted pellets.
  * [This is the one that they used. ](https://www.robotdigg.com/product/1719/Precious-Plastic-design-single-screw-and-barrel-for-extrusion-machine)
  * [This is one that we would use. ](https://www.robotdigg.com/product/1604/3D-Printing-pellet-extruder-screw-and-barrel)
* We are allowed to machine things, but ideally we would use easier materials to get.
[[/images/SpoolingMachine.jpg|Image of spooling machine from previous senior design team]]

# 2023-10-16
Team meeting
## Updates
* Blake:
* Mikey: Free pellets? Reaches out, put in contact with Mark, gave insight, company, interest form, free pellets, order some pellets ourselves
* Tim:
* Ethan: Printer Level, Benchy attempt, sent connect invitations to Dr. Kerrigan and expert
* Kay: Custom J-head possibility
* Daniel:
## Goal
* End of October
* Have a plan to get a prototype by the end of November.
* What will the prototype tell us?  If screw geometry works
* What will calculations tell us?  Cost, power to melt, torque
* Dr. Kerrigan design recommendations from patent

## OPR Prep and things that need to happen
* Blake
* Daniel
* 10 quizzes
* Next Tuesday: Hazard analysis (Tim and Ethan are writing, Blake and Kay are reviewing)

## Options:
 1. Pick method
 2. Figure out sizing

* Amazon barrel and screw, just use small pellets
* Custom J-head with custom screw
* Custom J-head with COTS screw
* Custom J-head with drill bit
* COTS from Harfington, parker hannefin, misumi, ect.
* All custom machined parts (like mahor v4)

## Action Items:
* Buy white PLA 4-5 mm
* Buy white PETG 4-5 mm
* RoboDigg Bit and Barrel
* Coffee Grinder
* Buy white PLA 1-2 mm (CANNOT FIND)
* Buy PLA Filament
* Ethan puts together buy form for Tina
* Modify robodigg screw to have 6mm diameter (look at Kerrigan patent for best diameter)
* Buy screw
* Daniel Test Plans from SDRD
* Record steps we have taken so far (Mikey)
* Contact Kerrigan’s Shoe company (Tim)
* Kay Follow up with Nick to modify head
* Follow up with Campbell for auger bit
* Follow up with Adam for auger bit
* Aluminum bit for custom machining (for now)
* Ethan worst case scenario analysis for melting plastic, also find torque maybe

# 2023-11-06
* Updated Adam on our purchases
  * Grinder - sort of works, it’s a process
  * Pellets - PLA is too hard to grind well, PP might be better
  * Robo Digg screw - small, our processed pellets do fit though.
  * Pellet processing
    * Espresso maker is a whole process to get the pellets to a small enough size.
    * It does get small enough after grinding, then blending.
    * Need to test it more
  * Heating element - Stock creality heat block that we can modify
* J-Head guy is ghosting Kay.
* It would be perfectly acceptable for us to design our own screw and or barrel, according to Adam.
* We should send him a screw we want machined and he’ll see if any of his connections can machine it.

# 2023-12-04
 * Update Adam on the custom screw
   * Some pellets get stuck, some don’t.  Ideally we would have the screw be 2mm bigger. 
   * He understands and approves the custom screw design as being a good solution
 * Custom barrel brainstorming
   * Adam wants to make sure that our heat block is where we want it before we machine it to avoid extra time machining and cost. Make it adjustable maybe.
 * Gave an update on the hopper system
   * Very rough right now, probably would work but it’s hefty and bulky
   * Going to go through design iterations 
 * Remote extrusion system through the flexible shaft
   * Need a longer shaft if it’s going to work
 * He gave a suggestion about machining the barrel to avoid the plastic melting when the fans turn off. 

# 2023-01-15
 * Feedback from Adam
   * Overall he’s happy with our progress and approves a prototype to be built.
   * He has found nearby machine shops with the required tools, need to provide Adam with the correct CAD once we finalize the screw design. 
 * Updated Adam with current design plans
   * Corrugated tubing
   * Pellet intake teapot
   * New screw and barrel designs
    * Mounting solutions
      * Custom heated insert
   * Potential spinning barrel solution, no screw needed
 * We have an OPR on Jan 25, and Milestone 1 on Feb 1

# 2024-02-02
 * Update on the screw
   * We bought two screws, long lead time so want an extra
   * Might have to sand down to get to a better finish
   * Adam couldn’t find someone to machine, so 3d printing is the best option
 * General updates on the progress of our printer
   * Barrel is in progress, having trouble machining it.  Working on a new design 
   * New hopper plans, use the extrusion bar
     * More new tubes
   * Mainly waiting on barrel because everything is built around it 
     * Once barrel is done, can print out of plastic to start working before the metal one is machined. 
   * Update on ceramic resin, not viable for many reasons
 * Update on the time study
   * Adam approves of the time study format, says it’s nicer than what industry does.
 * Overall Adam is happy with our progress. 

# 2024-02-16
 * Updated Adam on the screw sizing
   * Slightly too big because designed around math, not real world sizings.
 * Using thermal epoxy to adhere the heat block to the barrel
 * Heat block will be machined, will see if we can drill it out by hand.
 * Update on the many tubes we’ve bought.

Adam told us about the verification process of his job and what needs to happen to get a product to pass audits.  Off topic but interesting. 

# 2024-03-01
 * Showed Adam our new extrusion system
   * Excited to see our progress and the fact that our screw actually extrudes
 * Adam is confident that we are in a position that if he has his child soon, we don’t need his supervision or meetings.  Basically, he believes we can finish this project on our own.
   * Might have to do that if he gets super busy with his family 
 * We need to improve the mounting system, make an extension for the limit switch. 
 * Also need to get the hopper working. 

Overall, he is pleased with our progress, and excited that we have a working extrusion system. 
