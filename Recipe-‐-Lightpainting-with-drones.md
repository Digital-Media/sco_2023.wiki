# !!!WORK IN PROGRESS!!!

## What you will need:

* a Tello drone
* some small lights you can mount onto the drone
* a PC with a wifi adapter
* a camera
* a room with enough space and lighting

![requiredItems](https://github.com/Digital-Media/sco_2023/assets/116873186/cf3e1e2e-9148-4f68-8b70-d307e0204fa1)


## Setup:
### 1. Get Python
For this project, Python has to be installed on the PC (the project was created with Python 3.9.13, but other 3.9 - maybe higher - versions should work as well). You can download the required version here: [https://www.python.org/downloads/](https://www.python.org/downloads/)

### 2. Create a local environment
When working with Python it is good practice to create a local environment for the project, where the required libraries are installed. This way you can prevent problems with different versions of a certain library being required by different projects. When using Visual Studio Code, comprehensive documentation on how to create a virtual environment can be found here: [https://code.visualstudio.com/docs/python/environments](https://code.visualstudio.com/docs/python/environments)

### 3. Install the required libraries
After creating the local environment, install the required libraries by running the following command in the terminal: 

 `pip install simple_pid matplotlib opencv-python mediapipe djitellopy opencv-contrib-python`

Ensure you are actually in the local environment; otherwise, the libraries will be installed globally.

When using the setup in Visual Studio Code described in the tutorial of step 2, the green (.venv) before the path indicates that the local environment is active:
![useVenv](https://github.com/Digital-Media/sco_2023/assets/116873186/5f34a4f6-dcc4-4cd3-b35b-c8b67590760b)


## The Tello Drone:
Now let's have a short look at some important facts about the Tello drone. 

### How does it fly?
It is a quadcopter, which means it has 4 propellers for flying. Two propellers on a diagonal rotate in the same direction, and the other two rotate in the other direction (see image below). This is why it is important to pay attention to, how the propellers are mounted onto the drone. The propellers with notches/markings rotate clockwise, and those without, rotate anti-clockwise.

![rotation](https://github.com/Digital-Media/sco_2023/assets/116873186/867ad30d-a87f-404c-8d51-486c2f883f37)


### How can I control it?
You have two options:
1. You can use the Tello App on your smartphone which provides a GUI to control the drone. 
2. You can write code to control the drone. To my knowledge, you can use Python, Scratch, or Swift. In this recipe, we will be working with the [DJITelloPy API](https://djitellopy.readthedocs.io/en/latest/tello/).

### How does it know where it is?
The Tello drone uses a Vision Positioning System. You can find it at the bottom of the drone. 

![visionPositioning](https://github.com/Digital-Media/sco_2023/assets/116873186/d2416fe3-887b-4711-ad10-7604824d638e)

This system is why it is important to still have some light in the room, even when doing light painting. Otherwise, the drone won't be able to orient itself and might fly around uncontrollably. The code execution breaks in cases where not enough lighting is available, mostly with error messages that are not 100% clear like: _error Not Joystick_. When this occurs, the drone initiates landing automatically, however, it will still fly around without a way of controlling it for a few seconds. Be careful if this happens to you, **the rotating propellers of the drone cut really great**, so **stay at a safe distance** and don't try to catch the drone! The propeller guards will prevent damage to the drone, in case it flies against a wall or something similar. Also, keep your houseplants safe!

### What does it want to tell me?
The Tello drone has a light next to the camera. This is used to communicate the state of the drone. The different states are as follows ([from the user manual](https://dl-cdn.ryzerobotics.com/downloads/Tello/Tello%20User%20Manual%20v1.4.pdf)):
* blinking in all colors -> the drone is turning on
* periodically blinking green twice -> Vision Positioning System is active
* blinks slowly in yellow -> Vision Positioning System is unavailable
* blinks quickly in yellow -> remote control signal was lost
* blinks slowly in red -> low battery
* blinks quickly in red -> critically low battery
* solid red -> critical error

![CameraPower](https://github.com/Digital-Media/sco_2023/assets/116873186/f8004503-72ab-476b-abac-b52104205273)


### Helpful resources summarized:
[Tello Website](https://www.ryzerobotics.com/tello) - with explanation videos and faq section

[DJITelloPy API Reference](https://djitellopy.readthedocs.io/en/latest/tello/) - here you can find all the commands that you can use in your Python code for the Tello drone.

[DJITelloPy GitHub Repo](https://github.com/damiafuentes/DJITelloPy?tab=readme-ov-file) - here you can also find some examples for the use of the DJITelloPy API.

[User Manual](https://dl-cdn.ryzerobotics.com/downloads/Tello/Tello%20User%20Manual%20v1.4.pdf) - User Manual of the Tello drone, providing information about the drone itself. 



## Steps:
### 1. Connect to the drone
After turning the drone on, a Wifi with the drone's name should appear in the available networks of your laptop. Connect to it.

![wifi](https://github.com/Digital-Media/sco_2023/assets/116873186/bcb2e813-7c8e-4b7f-905f-47e08ed82bc9)

### 2. Test if the connection worked
Create a new Python file with the following code, to test if the connection worked.
```
from djitellopy import Tello

tello = Tello()

tello.connect()
tello.takeoff()

tello.move_left(20)
tello.move_up(20)
tello.rotate_clockwise(90)

tello.land()
```

If you run the code, the drone should take off, move to the left, afterward move up, and then rotate 90 degrees clockwise.
In case it does not work, make sure the drone is still turned on and connected. Furthermore, ensure that there is enough lighting and that the floor is not plain white or black or a tiled pattern, as this can also lead to problems with the Vision Positioning System.