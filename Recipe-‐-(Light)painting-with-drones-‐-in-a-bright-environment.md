In this project, we will have a look at how the Tello drone from DJI can be programmed using Python. In the end, we will implement an application where the drone will fly along the path specified in an OBJ file, to create light paintings.


# What you will need:

* a Tello drone
* a PC with a wifi adapter
* a room with enough space and light
* (four small lights you can mount onto the drone)
* a camera + a way to create long exposure images (see [Step #6](https://github.com/Digital-Media/sco_2023/wiki/Recipe-%E2%80%90-Lightpainting-with-drones-%E2%80%90-in-a-bright-environment#6-capture-the-image))
* (Blender or a similar application)

![requiredItems](https://github.com/Digital-Media/sco_2023/assets/116873186/cf3e1e2e-9148-4f68-8b70-d307e0204fa1)


# Setup:
## 1. Get Python
For this project, Python has to be installed on the PC (the project was created with Python 3.9.13, but other 3.9 - maybe higher - versions should work as well). You can download the required version here: [https://www.python.org/downloads/](https://www.python.org/downloads/)

## 2. Create a local environment
When working with Python it is good practice to create a local environment for the project, where the required libraries are installed. This way you can prevent problems with different versions of a certain library being required by different projects. When using Visual Studio Code, comprehensive documentation on how to create a virtual environment can be found here: [https://code.visualstudio.com/docs/python/environments](https://code.visualstudio.com/docs/python/environments)

## 3. Install the required libraries
After creating the local environment, install the required libraries by running the following command in the terminal: 

 `pip install simple_pid matplotlib opencv-python mediapipe djitellopy opencv-contrib-python`

Ensure you are actually in the local environment; otherwise, the libraries will be installed globally.

When using the setup in Visual Studio Code described in the tutorial of step 2, the green (.venv) before the path indicates that the local environment is active:
![useVenv](https://github.com/Digital-Media/sco_2023/assets/116873186/5f34a4f6-dcc4-4cd3-b35b-c8b67590760b)


# Tello Drone FAQ:

## How does it fly?
It is a quadcopter, which means it has 4 propellers for flying. Two propellers on a diagonal rotate in the same direction, and the other two rotate in the other direction (see image below). This is why it is important to pay attention to, how the propellers are mounted onto the drone. The propellers with notches/markings rotate clockwise, and those without, rotate anti-clockwise.

![rotation](https://github.com/Digital-Media/sco_2023/assets/116873186/867ad30d-a87f-404c-8d51-486c2f883f37)


## How can I control it?
You have two options:
1. You can use the Tello App on your smartphone which provides a GUI to control the drone. 
2. You can write code to control the drone. To my knowledge, you can use Python, Scratch, or Swift. In this recipe, we will be working with the [DJITelloPy API](https://djitellopy.readthedocs.io/en/latest/tello/).

## How does it know where it is?
The Tello drone uses a Vision Positioning System. You can find it at the bottom of the drone. 

![visionPositioning](https://github.com/Digital-Media/sco_2023/assets/116873186/d2416fe3-887b-4711-ad10-7604824d638e)

This system is why it is important to still have some light in the room, even when doing light painting. Otherwise, the drone won't be able to orient itself and might fly around uncontrollably. The code execution breaks in cases where not enough lighting is available, mostly with error messages that are not 100% clear like: _error Not Joystick_. When this occurs, the drone initiates landing automatically, however, it will still fly around without a way of controlling it for a few seconds. Be careful if this happens to you, **the rotating propellers of the drone cut really great**, so **stay at a safe distance** and don't try to catch the drone! The propeller guards will prevent damage to the drone, in case it flies against a wall or something similar. Also, keep your houseplants safe!

## What does it want to tell me?
The Tello drone has a light next to the camera. This is used to communicate the state of the drone. The different states are as follows ([from the user manual](https://dl-cdn.ryzerobotics.com/downloads/Tello/Tello%20User%20Manual%20v1.4.pdf)):
* blinking in all colors -> the drone is turning on
* periodically blinking green twice -> Vision Positioning System is active
* blinks slowly in yellow -> Vision Positioning System is unavailable
* blinks quickly in yellow -> remote control signal was lost
* blinks slowly in red -> low battery
* blinks quickly in red -> critically low battery
* solid red -> critical error

![CameraPower](https://github.com/Digital-Media/sco_2023/assets/116873186/f8004503-72ab-476b-abac-b52104205273)


## Helpful resources summarized:
[Tello Website](https://www.ryzerobotics.com/tello) - with explanation videos and faq section

[DJITelloPy API Reference](https://djitellopy.readthedocs.io/en/latest/tello/) - here you can find all the commands that you can use in your Python code for the Tello drone.

[DJITelloPy GitHub Repo](https://github.com/damiafuentes/DJITelloPy?tab=readme-ov-file) - here you can also find some examples for the use of the DJITelloPy API.

[User Manual](https://dl-cdn.ryzerobotics.com/downloads/Tello/Tello%20User%20Manual%20v1.4.pdf) - User Manual of the Tello drone, providing information about the drone itself. 



# Steps:
## 1. Connect to the drone
After turning the drone on, a Wifi with the drone's name should appear in the available networks of your laptop. Connect to it. The wifi name starts with _TELLO-_ followed by a combination of 6 letters and numbers. For drones provided by the FH the drone's unique name is noted on the sticker on top of the drone. 

![wifi](https://github.com/Digital-Media/sco_2023/assets/116873186/bcb2e813-7c8e-4b7f-905f-47e08ed82bc9)

## 2. Test if the connection worked
Create a new Python file with the following code, to test if the connection worked.
```
from djitellopy import Tello

tello = Tello() # create Tello object

tello.connect() # Enter SDK mode. Has to be called before any of the control functions.
tello.takeoff() # Automatic takeoff

tello.move_left(20) # Fly 20 cm left
tello.move_up(20) # Fly 20 cm up
tello.rotate_clockwise(90) # Rotate 90 degree clockwise

tello.land() # Automatic landing
```

If you run the code, the drone should take off, move to the left, afterward move up, and then rotate 90 degrees clockwise.
In case it does not work, make sure the drone is still turned on and your laptop is connected. Furthermore, ensure that there is enough lighting and that the floor is not plain white or black or a tiled pattern, as this can also lead to problems with the Vision Positioning System.

## 3. Mount the lights onto the drone
For me, it looked something like this. I tried to have the two lights in the front facing towards the camera I would use to capture the image. The two lights in the back were facing the floor, trying to have a bit more lighting on the floor for the Vision Positioning System. For the two lights in the back, it is important to ensure, that they do not cover parts of the Vision Positioning System.


note: I later tried flying without the lights, while capturing an image. With the Slow Shutter App this also works, as the white parts of the drone create a path. (See examples at the bottom)

![lightsOnDrone](https://github.com/Digital-Media/sco_2023/assets/116873186/6641562b-a7d9-4f54-b81e-9f9d6813755b)

## 4. Create an OBJ file
In the following one possible workflow for creating a path for the drone to fly is described. There are multiple other possibilities. The only thing to take care of is that the next line always starts at the same vertex, the line before ended. 
### a) open Blender
To create a path that the drone should follow, open Blender or the program of your choice, the following section will explain the process in Blender.

### b) create a single vertex
First, delete all objects in the scene. Then **create a single vertex** _Add ->  Mesh -> Single Vert -> Add Single Vert_.

![01_addSingleVert](https://github.com/Digital-Media/sco_2023/assets/116873186/28abf3eb-4cdb-43ba-83f8-0606348f83fa)

### c) extrude and build up the object
Then use the extrude tool, to add more vertices connected by lines. To do so, select the vertex you just created and press _e_ on your keyboard, this activates the extrude tool. By moving the mouse you can change the position of the new vertex. By clicking the left mouse button, you can place the vertex at the current position. To extrude along one of the axes, press _x_, _y_, or _z_ after pressing _e_ to extrude along that axis. 

![02_extrude](https://github.com/Digital-Media/sco_2023/assets/116873186/1d8d5499-cbb8-4997-8ef3-9d73ed77e746)

Note:
- 1 unit in Blender is 1 m in the real world for the given tutorial.
- To prevent the drone from flying into the ground, start with the first vertex in (0,0,0) and model upwards.
- To connect two vertices that already exist, select them and press _f_.

### d) cleanup the object
Remove duplicate vertices by pressing a and then m. A dialog should pop up, select the option 'By distance'.

### e) export the object
Once you are finished modeling your object, export it as an OBJ file _File -> Export -> Wavefront (.obj)_.
When exporting, ensure that none of the checkboxes is ticked as shown in the image.

![Untitled (1)](https://github.com/Digital-Media/sco_2023/assets/116873186/909ff55f-437b-43e0-b164-27d1159659fd)

### f) check if lines are in the correct format
For the drone to be able to fly the path of the object, the end point of one line has to be the start point of the next line. To ensure this is the case, open the OBJ file using a text editor and adapt accordingly if needed.

<img src="https://github.com/Digital-Media/sco_2023/assets/116873186/37a29e6a-8909-4ebe-ae59-6341d04df0bd" height="400">


## 5. Read the OBJ file and fly the path
Create a new Python file with the following code. It allows the user to select an obj file from the file explorer. The drone then flies the path defined in the obj file. Only files with one connected line work.

At first, the necessary libraries are imported.
```
import sys
from djitellopy import Tello
import tkinter as tk
from tkinter.filedialog import askopenfilename
```
Then the Tkinter library is used to open a dialog, where the user can select an obj file from their file system. The selected file path is stored in the variable `filename`.
```
# user has to choose an obj file that should be used
tk.Tk().withdraw() 
filename = askopenfilename(filetypes=[("OBJ files", "*.obj")])
```

Afterwards, the file content is read. The structure of the OBJ file is used to retrieve the required data. It iterates through each line, and if the line starts with 'v' (vertex), the vertex information is stored in an array. If the line starts with 'l' (line), the vertices are appended to another array storing all vertices in the order that the drone should fly by them.
```
# read data from obj file
vertices = []
verticesInFlightOrder = []
with open(filename, 'r') as obj:
    data = obj.read()
    lines = data.splitlines()

    for line in lines:
        elem = line.split()
        if elem:
            if elem[0] == 'v':
                v = [int(float(elem[1])*100), int(float(elem[2])*100), int(float(elem[3])*100)] # adapt *100 if needed
                vertices.append(v)
            elif elem[0] == 'l':
                # obj file starts indexing vertices at 1!
                if len(verticesInFlightOrder) == 0:
                    verticesInFlightOrder.append(vertices[int(elem[1])-1])
                    verticesInFlightOrder.append(vertices[int(elem[2])-1])
                elif verticesInFlightOrder[-1] == vertices[int(elem[1])-1]: # index -1 is the last element in a list
                    verticesInFlightOrder.append(vertices[int(elem[2])-1])
                else:
                    print("Error: vertices in obj file are not all connected a consistent line")
                    sys.exit(1)
            else:
                pass
```

Finally the DJITelloPy API is used once again to tell the drone where to fly. This time, the `go_xyz_speed(x,y,z,speed)` method is used. This tells the drone to fly to (x, y, z) relative to the current position, while speed defines how fast it goes in cm/s.
```
tello = Tello()

tello.connect()
tello.takeoff()
tello.move_up(100)

for i in range(len(verticesInFlightOrder)-1):
    vector = [verticesInFlightOrder[i+1][j] - verticesInFlightOrder[i][j] for j in range(len(verticesInFlightOrder[i]))]
    tello.go_xyz_speed(vector[0], vector[1], vector[2], 30)

tello.land()
```

## 6. Capture the image
To capture the long exposure image I used the Slow Shutter app on an iPhone. This app allows you to create long-exposure photography easily with the iPhone. Alternatively, you could capture a video and combine the frames into an image in Photoshop as explained in this video [https://www.youtube.com/watch?v=amC606SLxCg](https://www.youtube.com/watch?v=amC606SLxCg).

# Examples
The diamond from the obj creation description above ended up not working at all, as one can see in the two images below. The accuracy with which the drone could be navigated by the Python API was not that good. I have not yet figured out why that is the case. Recalibrating the drone did not help, different lighting and removing the mounted lights at all did not change anything about it either.

<img src="https://github.com/Digital-Media/sco_2023/assets/116873186/3448f618-3642-4966-bf8d-4c9a29c4ef5a" height="500">
<img src="https://github.com/Digital-Media/sco_2023/assets/116873186/1435050a-26c5-4e1b-b11d-fc84192c70cf" height="500">

In the end, some paths that don't require the same point to be crossed twice to look good worked out decently. The spiral was captured without any lights mounted to the drone.

<img src="https://github.com/Digital-Media/sco_2023/assets/116873186/be4f141c-3f4b-42b5-a50b-21134ebb9a24" height="500">
<img src="https://github.com/Digital-Media/sco_2023/assets/116873186/2b17c60e-c6ee-4875-b5da-91402a2a72cb" height="500">
<br>
<img src="https://github.com/Digital-Media/sco_2023/assets/116873186/fad069c0-3ec6-4916-b3dd-e8e9f4bb7853" height="500">
<img src="https://github.com/Digital-Media/sco_2023/assets/116873186/a775075c-f754-4bda-a147-f04370d6b211" height="500">
