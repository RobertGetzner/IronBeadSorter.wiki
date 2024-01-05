# Iron Beads Color Sorting Machine

### Project Description

video of my machine at work: https://youtu.be/-1g7FlirL24?si=2sxevFrEANPfYl3M

Inspired by the challenge of sorting mixed-up iron beads, this project presents an innovative Iron Beads Color Sorting Machine. The machine utilizes an USB camera connected to a PC, OpenCV for image processing, and an Arduino UNO with EasyStepper shields to control two stepper motors.

The machine operates by analyzing images from the USB camera for circular shapes, masking the found circles, and comparing the remaining histogram to histograms of training images. These training images are created using the same machine but with slightly different Python coding. The color class similarity threshold was determined through a series of experiments.

The overall control flow of the machine involves turning the isolator until a circle is detected in the image from the USB camera. The machine then halts, takes up to three additional images, and analyzes each image to find the color class of the bead. The turntable is moved to the position according to the color class.

The Arduino only controls the movements of the 'bead isolator' and the turntable, while the overall control flow, image processing, and image analysis are handled by a Python program on the PC.

### Design Goals
The primary goal was to create a sorted collection of iron beads. The machine was designed with no 3D printing involved, and the image processing is done on the PC to avoid hardware optimization of software. The final version of the bead isolator is made of cardboard and a plant pot.

### Challenges and Solutions
Isolating the beads was a significant challenge due to their lightweight and tendency to tilt or roll. To address this, the bead isolator moves with short intermediate stops to create a shuffle, removing beads blocking the 'ejector hole'. 

Color recognition was another challenge due to the similar colors of the beads. To optimize the color recognition program logic, an additional Python program will be used to analyze the training pictures. Depending on the findings, the image analysis logic might be adapted. Another approach could be to pass the images to an online image analysis model to ask it for the color. 

### Future Improvements
Plans for future improvements include optimizing the mechanics of the bead isolator, possibly changing it to a "wheel" that picks up exactly one bead at a time.

Please note that you'll need to manually create this page on your GitHub repository's wiki section. Let me know if there are any changes you would like to make.