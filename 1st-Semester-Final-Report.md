## Section I: Introduction     
As plastic 3D printing gains more traction, hobbyists and engineers have contemplated ideas to improve printing procedures. Vidette Maker Group, the sponsor of our team’s senior design project, is a local engineering club that works to come up with new ideas and innovations. Adam Johnson represents the maker group and he challenged us to modify the extrusion process of an existing 3D printer to accept pellets rather than filament. This modification would make the 3D print more environmentally friendly and cheaper with use of pellets over processed filament rolls. We are modifying an Ender-3 3D printer to accept the pellets, and the other main goal is to make this project and modification open source. This will provide repeatable instructions for hobbyists to modify their printers at home through following an assembly guide with steps, parts, and a time study. This design report aims to walk through our problem definition, system overview, virtual prototype, and finalized budget. Our team (The Vinyl Velociraptors) have been working on these four categories for the last three months and this document will be a compilation of the data and progress we have made.

## Section II: Problem Definition
A majority of existing 3D printers utilize plastic filament as the build material.  Plastic pellets are melted down and used to produce filament. This process takes time, money and causes pollution to produce. 3D printing using the plastic pellets is a way to bypass the filament fabrication process, however there are very few 3D printers that utilize the virgin pellets directly. Furthermore, these printers are prohibitively expensive for the general hobbyist. This project aims to provide open source instructions to modify an existing Ender 3 V1 to utilize pellets.

## Section III: System Overview
The proposed system is a pellet 3D printer built upon the Ender 3 V1 platform, introducing an innovative approach to filament extrusion using pellets instead of traditional filament spools. This section provides a comprehensive overview of the entire design, highlighting the critical subsystems and their roles in achieving the system's functionality.

The system begins with a hopper containing the pellets mounted atop the Ender 3 V1’s gantry. A pellet intake skirt, connected to the extrusion barrel via a silicone tube, facilitates the transfer of pellets into the system. The pellet intake system ensures a steady supply of pellets to the hotend, allowing for continuous printing without needing pre-made filament spools. This design eliminates the limitations imposed by traditional filament spools, offering cost-effectiveness and enabling the use of a broader range of materials and color combinations in pellet form. 

Pellets are gravity fed into the barrel, where a drill bit is employed to facilitate their entry. The barrel is heated with a stock Ender heater block, chosen for its ease of implementation and compatibility with the existing Ender 3 heat cartridge and thermistor. This heater block is installed at the tip of the barrel, near the nozzle, in order to melt the pellets as they progress toward the nozzle. The hotend and barrel subsystem is crucial for transforming pellets into molten material, ready for extrusion through the nozzle. 

A drill bit, inserted into the hotend barrel, is driven by a stepper motor. This motor has a built in 5:1 gearbox and is connected to the drill bit through a coupler. The drill bit and geared stepper motor ensures a controlled and consistent feeding of pellets into the hotend barrel, contributing to the overall accuracy and reliability of the 3D printing process. Furthermore, this system allows for interchangeable extrusion screws, which will be used to determine the optimal geometry for extrusion.

The system is seamlessly integrated with the Ender 3 V1's software, allowing users to control the pellet feeding process, temperature settings, and other parameters. Ender software integration ensures user-friendly control of the 3D printing process, making it accessible to experienced and novice users.

The proposed pellet 3D printer design offers a more economical and versatile solution for 3D printing enthusiasts. It enables using a broader range of materials and color combinations in pellet form, while also reducing material costs and waste. Integrating the Ender 3 V1 platform ensures compatibility with existing systems, including all safety features, and provides a familiar interface for users. Detailed specifications, technical aspects, and performance parameters will be explored in subsequent sections, building upon this broad overview of the pellet 3D printer system.

## Section IV: Alternative Solutions Analysis Reviews
The ASA forced our group to critically consider what would work. The heating element and extrusion screw were the two most critical components considered in our ASA. As we thought about how different components would interact, the rankings of our parts changed.
For the heating element, our alternatives included a band heater, a coil heater, and a cartridge heater similar to the Ender’s 40W heat cartridge. Currently, the Ender-3 uses a cartridge style heater block. Initially, the band heater looked promising while we were still considering making the system out of common-off-the-shelf parts (COTS). After considering the difficulties of finding a nozzle with English units and interfacing the band heater with the Ender-3, we decided to use the Ender-3’s onboard heat cartridge.
The other selected component of interest, the extrusion screw, also saw revision. After searching the internet for solutions, our team evaluated three options for the extrusion screw:
* A 5/16 inch drill bit
* A prefabricated logarithmic screw from Amazon
* A custom-machined logarithmic screw from Xometry

Criteria include pressure build-up, stepper motor coupling, and availability. There are significant price differences between the similarly weighted parts. Ease of procurement is deemed crucial, while the differences in usable lifetime between the options are seen as the least important criteria. After ranking and analysis, the auger drill bit and the logarithmic screw from Amazon are identified as the top solutions.

However, after further testing, we decided to add the ability to handle virgin pellets to the list of required criteria. This decision resulted from an extensive pellet grinding process, which we decided would not be feasible with our idea of a practical pellet printing modification.

## Section V: Virtual Prototype
The subsystems work together to intake pellets and extrude them in a consistent, molten plastic line at a constant temperature and flow.

First, the Pellet Intake introduces pellets to the system through a funnel. While there are a multitude of different methodologies to create a funnel, the likely solution is a 1L bottle due to its availability and cost. This funnel leads to the intake skirt through slick silicone tubing. Gravity drives the pellets down the funnel and into the intake skirt. The intake skirt consists of a sliding piece to enclose over the barrel and bit combination and allow for free rotation of the bit.

The intake skirt is a landing area for pellets awaiting the extrusion system’s extruder screw. This screw is joined to the 5:1 gearbox and stepper motor assembly via a coupler that will account for misalignment between the barrel and motor assembly.  To allow the entire assembly to move at a reasonable speed , the weight attached to the x-axis must be kept under 0.24 pounds. To facilitate this, the gearbox and motor assembly will be located independent of the x-axis movement mechanism via a flexible drive shaft. As the extruder screw rotates, the large threads, or “flights”, push at least one pellet downward into the barrel, reaching the hotend.

Now entering the Hotend assembly, the pellet is gradually heated up through the walls of the barrel as it travels downwards, the heat originating from the heat cartridge. The heat cartridge is connected to the bottom of the barrel to concentrate the heat at the point of extrusion.

Overall, accessibility to hobbyists is our main design constraint. The pellet printing system must be purchased and assembled by a hobbyist. Ender-3 printers are extremely popular and open source. Consequently, all modifications involve this machine.

Print speed, printing temperature, consistent extrusion rate, and overall print quality are key performance indicators of our printer’s success. Tied to the key performance indicators are thermal output, extruder mass, consistent pellet feeding, and extruder screw geometry.

## Section VI: Hazard Analysis
The main hazards of the pellet 3D printer device comes in the form of the heating system and the control system.  The pellet 3D printing team has determined that the highest danger hazard to the device is thermal runaway, which happens when the control system continuously heats the heater block.  While the chances of this occurring are quite low, the severity of the failure makes it an important hazard to design around.  To prevent thermal runaway from occurring, the device has been designed to utilize the control systems and safety features of Creality’s Ender 3 V1.  This includes a feature that detects abnormally high temperatures.  Another solution to thermal runaway is proper wire management.  In order to maximize the life of the thermistor, special care will be taken to ensure that there is minimal strain on the thermistor cables.

Another high risk hazard of this device is extrusion screw jamming.  While the consequences of a jammed screw are relatively low, the high probability of it occurring and the low likelihood of catching the failure cause it to be a serious hazard to consider.  The most likely cause of screw jamming is outside contaminants entering the pellet intake system.  Contaminants that don’t melt or are too large will, in the best case, prevent flow. In the worst case the screw will lock up, potentially damaging the stepper motor and the screw.  To prevent outside contaminants from entering the pellet intake system, this device will have a covered intake system to prevent stray objects from falling into the intake system.

Other hazards to consider come in the form of pellet material.  Some plastic materials can release toxic fumes when melted, so it is important to know the dangers of each plastic material used in the device.  The pellet printer design group has decided to use polypropylene, which is nontoxic and safe to melt.  However, if a user decides to use a different material, such as ABS, it is recommended to use the device in a well-ventilated area.  The device no longer requires the shredding of pellets, and so there is no longer any danger of inhaling shreds of plastic.

## Section VII: Requirements Verification
The system satisfies requirement SDRD 1.1 and 1.4 through its current physical implementation with the Ender 3 V1.  The design satisfies SDRD 1.2 through its hopper design, along with a properly sized screw design.  It has yet to be tested if the system satisfies SDRD 1.3, but if there are pellets of ABS, PETG and TPU small enough to fit in the screw, then the current design of the system will satisfy 1.3.

SDRD sections 2-3 refers to the assembly instruction requirements, and time study requirements.  Both of these requirements require a fully assembled system, and so have not been satisfied yet.  However, once an assembled system is made, there is no obstacle to the construction of an assembly instruction manual or a time study.

SDRD section 4 refers to the performance of the system.  The current design of the system will be able to print objects, with verification coming in form of the ability to extrude plastic.  It is currently unknown as to the print quality of the system, and as such this requirement has not been fully satisfied yet.

SDRD section 5 refers to physical dimensional requirements.  It has been determined that the extrusion system will need to be under 2 pounds, satisfying SDRD 5.2.  Furthermore, with this low weight comes a low size, satisfying SDRD 5.1.

SDRD section 6 refers to accessibility requirements.  SDRD 6.1 is verified through the current use of off the shelf parts.  6.2 is verified through the current cost of the system being estimated at $120, and although this price may increase with the new requirement of a custom screw, this would still be under the $350 requirement.  Requirements 6.3-6.7 are verified through the design process and the current BOM.  Parts are unmodified, or lightly modified with common tools, and all parts have been documented.  Finally, requirement 6.8 is verified through the process that is being implemented to order the custom logarithmic screw, as it is a special part that is not sold anywhere else.

## Section VIII: Facilities and Equipment
The current prototype our group has presented does not require any facilities or equipment outside of gellersen. With the 3D printing lab and machine shop, we were able to build our testing rig and modify parts. For future extrusion screw iterations, we will require an outside machine shop with a swiss lathe. Our customer has located such a shop. We will focus on these screw iterations next semester, and outline all the tools that it takes to create it in future documents.

## Section IX: Personal Qualifications
We all started at different understanding levels of 3D printers, but through continued research the team has gained crucial knowledge on how it works. We have been able to combine knowledge about competitive products, modification methods, and material properties of plastic to modify our Ender-3 to print with pellets. Our group consists of six members. Four of which are Mechanical Engineers, the other two are Electrical Engineers.

Ethan Storer - Ethan came into the project with a lot of 3D printing experience. He has built his own Ender-3 at home, and used the 3D printing lab for over three years. He understands how heat transfer works, and frequently draws creative solutions in his engineering notebook. He has been able to manipulate CAD files and solidworks to run tests and plan how our final design should work.

Kay Shoolian - Kay brings his heat transfer knowledge to the project as well as his prototyping capabilities. He has been instrumental in modeling the thermal profile of our screw and barrel designs. Kay has helped in assembling the different physical prototypes for verifying our design and our project checkpoints.

Daniel Heinrich - Daniel brings a unique perspective to the team through his mechanical background and his internship over the summer. He has skills in operating a CNC machine, and helps to keep discussion going in the group to meet deadlines. His mindset on ‘just attempting’ to make it work has helped our team to progress forward through the design process, and we have been able to come up with a function prototype with his assistance.

Blake Andrew - Blake is a mechanical engineer who brings a wealth of 3D printing experience to our group. He has two 3D printers of his own. One of which is the same model as our printer we are modifying for our project. His background knowledge of 3D printing has allowed our group to quickly experiment with various modifications and 3D printing techniques.

Timothy Ziemann - Timothy is an electrical engineer that has done independent study in the past, is co-president of robotic football, and works for the Hesse center. Through his tutoring and classes, he has developed a great understanding of circuits and electrical components. He helps keep the group on time with assignments, and does a good job problem solving issues that we have run into. Tim is also an absolute G.

Mikey Pinchok - Mikey, our group's second electrical engineer, is our group leader. He keeps us on task and ensures the work is divided up evenly. His consistently strong work ethic keeps meetings on task and work is completed in a timely manner. Mikey’s knack for problem solving has allowed the group to push past design challenges multiple times.

Overall, our team all brought unique perspectives to the project. We then combined those perspectives with the same research and helped each other to gain a better understanding on how we can complete our customers requests. As a team of six, we have furthered our understanding of the engineering process and are excited to complete our project next semester!

## Section X: Budget
When looking at the budget for the project, we decided to split the modification into three subsystems. The three main parts are the Hotend, Pellet Intake, and Extrusion. The hotend came out to be the most expensive of the three categories including; 1 heat block ($8), 1 nozzle ($9), 1 cooling fan ($8), 2 test screws ($160), and 2 test barrels provided by Valparaiso University. This totals the hotend section to be $345.00. The next most expensive subsystem was the extrusion system including; 1 Ender-3 3D printer ($150), 1 barrel ($12), 1 screw ($28), 1 coupler ($11), 1 stepper & gearbox ($37), and 1 drill bit ($10). This totals the extrusion section to be $248.00. The least expensive subsystem was the pellet intake including; 1 assembly screw ($10), 1 flexible shaft ($9), 1 PETG filament roll ($18), 1 heated insert ($16), 1 tubing part ($13), 1 espresso grinder ($80), and 1 blade grinder ($20). Table 1,2, and 3 below show the three subsystem budget breakdowns. They contain the component, purpose, contact information, sourcing, and price for each part.

## Section XI: Conclusion
The Vinyl Velociraptors will be using a modified Ender 3, printed parts, common off the shelf parts, and publicly available custom parts to create the subsystems for the Ender-3. The pellet intake, extrusion, and hotend systems come together to create a pellet extrusion 3d printer at a hobbyist price point. The team will be using proven design theories and systems to ensure the assembled system will work to our set standards. The current prototypes validate both designs in different ways.  Each with advantages and disadvantages which will need further testing. These future tests will impact the direction the printer modification will take. Once a finalized prototype is assembled, the finer details can be addressed. To complete the customer requests, an assembly guide with an accompanying time study will be made. This will be constructed once the modification is entirely finalized. The 3D printer modification is on track to be completed on schedule and on budget.

## Figures and Tables

[Figure 1 System Overview]

Figure 1. The extruder system is broken up into three main subsystems: Hotend, Extrusion, and Pellet Intake. The subsystems work together to intake pellets and extrude them in a consistent, molten plastic line at a constant temperature and flow.

[Figure 2 Printhead Speed vs. Weight]

Figure 2. Maximum printhead mass must decrease in order to increase maximum print speed.

[Figure 3 Thermal Analysis]

Figure 3. The extruder temperature drops off quickly, even only with ambient convection. Polypropylene, abbreviated as PP in the industry, is the main material this project focuses on printing due to its ubiquity in the injection molding industry.

[Table 1]

Table 1 Detailed Budget Breakdown

[Table 2]

Table 2 Detailed Budget Breakdown (cont.)

[Table 3]

Table 3 Detailed Budget Breakdown (cont.)

[Table 4]

Table 4. Alternative Solutions Analysis Criteria and Weighting

## References
[1] “Irwin® 1/4" x 8" Auger Drill bit,” IRWIN® 1/4" x 8" Auger Drill Bit at Menards®, https://www.menards.com/main/tools/power-tool-accessories/drill-bits-accessories/irwin-reg-8-auger-drill-bit/49904/p-1444436169726-c-10079.htm (accessed Oct. 9, 2023)

[2] 3D printer T8 lead screw rigid shaft coupler clamp stepper ... - amazon.com, https://www.amazon.com/Printer-Coupler-Stepper-Coupling-5x8x25mm/dp/B089G5LY9N (accessed Oct. 9, 2023).

[3] Amazon.com: Polisi3d DIY parts pellet feeding screw rod and heat break ..., https://www.amazon.com/Pellet-Feeding-extruder-Printer-Accessories/dp/B081NG8PN   (accessed Oct. 9, 2023).

[4] “DIY parts pellet feeding screw rod and heat break Tube Holder,” polisi3d.com, https://polisi3d.com/shop/uncategorized/polisi3d-diy-parts-pellet-feeding-screw-rod-and-heat-break-tube-holder-for-pellet-extruder-large-format-3d-printer-accessories-and-particle-blast-cleaning-machine-use/ (accessed Oct. 9, 2023).

[5] S. Whyman, K. M. Arif, and J. Potgieter, “Design and development of an extrusion system for 3D printing biopolymer pellets,” The International Journal of Advanced Manufacturing Technology, vol. 96, no. 9–12, pp. 3417–3428, 2018. doi:10.1007/s00170-018-1843-y

[6] Long-life bolts-what are the options?, which is the best one?, https://verticalsection.caves.org/nh/47/bolting.pdf (accessed Oct. 9, 2023). 

[7] My fully upgraded ANET A8 caught fire yesterday and almost burned my house down. Reddit. (n.d.). https://www.reddit.com/r/3Dprinting/comments/a8g0dz/my_fully_upgraded_anet_a8_caught_fire_yesterday/#:~:text=90%25%20of%20the%20%E2%80%9Cprinter%20caught,t%20use%20an%20Anet%20A8 

[8] Polygenis, T. (n.d.). What is 3D printer thermal runaway and how to prevent it. Wevolver. https://www.wevolver.com/article/what-is-3d-printer-thermal-runaway-and-how-to-prevent-it

## Appendices

### Appendix I: MATLAB Code for Maximum Extruder Mass Analysis
```
torque = 0.4; % N-meters
radius = 0.015; % meter, converted from 1.5 cm
gantry_length = 0.345; % meter
% print_speed = [0.03, 0.04, 0.05, 0.06, 0.07, 0.08]; % meter/sec
print_speed = linspace(0.01, 0.1, 10)
force = radius / torque; % newtons

work = force * gantry_length; % joules

travel_time = print_speed ./ gantry_length; % meters per second

power = work * gantry_length; %watts

mass = power./(print_speed * gantry_length); %kg

pounds = mass * 2.205; % convert to pounds

plot(print_speed, pounds, 'bo', 'MarkerSize',15)
xlabel('print speed')
ylabel('maximum mass')
title('Maximum weight for Ender-3 extruder assembly')
figfix()
yline(0.24,'-',{'Current Printhead Mass'});
```