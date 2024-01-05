# Description


My iron beads color sorting machine uses an USB camera (connected to PC), OpenCV on my PC and an Arduino UNO with EasyStepper shields to control the two stepper motors. For color identification the images from the USB camera are analysed for circular shapes, masked with found circles and the remaining histogram compared to histograms of training images. The training images are created using the same logic and machine.

Github: https://github.com/RobertGetzner/IronBeadSorter 
Link to Video: 
https://youtu.be/-1g7FlirL24?si=2sxevFrEANPfYl3M

# The overall control flow is: 

1. turn the isolator until the python program detects a circle in the image from the USB camera. 
2. halt, when a circle is detected. Take up to three aditional images. For each image: 
	1. mask the image
	2. to find the color class of the bead: compare the image histogram of hue and saturation to the pre-loaded histograms (H, S) of training images 
	3. If a similarity is bigger than a treshold accept the found color class and stop color detection 
	4. if three images have been analyzed, accept the color class, if all three images resulted in the same color class
3. Move the turntable to the position according to the  color class
	1. bin 0 is the 'lump collector'
	2. the assignment of the other 13 bins is pre-defined in the python program. Different assignment groups are required because there are more than 13 bead colors

The arduino only controls the movements of the 'bead isolator' and the turntable. The arduino waits for a command on the serial interface and moves either the bead isolator or the turntable accordingly. The overall control flow, image processing and image analysis runs in a python program on the PC; this program sends commands to the arduino over the serial interface. 


# Design goals

- Sorted iron beads (obviously manual sorting would have been cheaper and faster overall but unacceptably dull)
- no 3d printing (I don´t own own a 3D printer and am not good in construction; previous versions of my bead isolator were made of cardboard and a lot of lego; the final version still has cardboard for the turntable and the bins and a plant pot for the isolator housing)
- no hardware optimization of software, therefore the image processing is on the PC


# Special challenges have been:

- isolation of the single beads
- the beads are small, light-weight (but heavy enough to block other beads from moving), round and edgy at the same time. So they can roll but also tilt. 
- the colors of the beads are similar and for the computer difficult to distinguish
- the step motors can have slack, if the load is too heavy. As I wanted to work without positioning recognition, the motor for the turntable must not accellerate, brake and turn too fast.  The "bead isolator" may get blocked, which is not automatically recognized. THerefore the machine must not run unattended. 
- Synchronization of serial communication between PC and arduino. 


# Open Issues

- Optimization of color recognition program logic, in particular of white, light grey, normal grey and black
- Optimization of color recognition mechanics: have beads always in same position and orientation, e.g. in combination with pickup wheel 
- Isolation of beeds too often doesn't pick up any bead: try another concept, e.g. with a kind of gear/wheel like in [video](https://youtu.be/Ew2EFa5V5R8)