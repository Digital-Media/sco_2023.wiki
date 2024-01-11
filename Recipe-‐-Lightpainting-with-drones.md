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
For this project, Python has to be installed on the PC (the project was created with Python 3.9.13, but other 3.9 - maybe higher - versions should work aswell). You can download the required version here: [https://www.python.org/downloads/](https://www.python.org/downloads/)

### 2. Create a local environment
When working with Python it is good practice to create a local environment for the project, where the required libraries are installed. This way you can prevent problems with different versions of a certain library being required by different projects. When using Visual Studio Code, a comprehensive documentation on how to create a virtual environment can be found here: [https://code.visualstudio.com/docs/python/environments](https://code.visualstudio.com/docs/python/environments)

### 3. Install the required libraries
After creating the local environment, install the required libraries by running the following command in the terminal: 

 `pip install simple_pid matplotlib opencv-python mediapipe djitellopy opencv-contrib-python`

Make sure you are actually in the local environment, as otherwise the libraries will be installed globally.

When using the setup in Visual Studio Code described in the tutorial of step 2, the green (.venv) before the path indicates that the local environment is active:
![useVenv](https://github.com/Digital-Media/sco_2023/assets/116873186/5f34a4f6-dcc4-4cd3-b35b-c8b67590760b)


## The Tello Drone:
**TODO: add short summary of the drone**
- how does it work
- what parts are where
- what do the light signals mean


### Helpful resources:
[Tello Website](https://www.ryzerobotics.com/tello) - with explanation videos and faq section

[DJITelloPy API Reference](https://djitellopy.readthedocs.io/en/latest/tello/) - here you can find all the commands that you can use in your Python code for the Tello drone.

[DJITelloPy GitHub Repo](https://github.com/damiafuentes/DJITelloPy?tab=readme-ov-file) - here you can also find some examples for the use of the DJITelloPy API.

[User Manual](https://dl-cdn.ryzerobotics.com/downloads/Tello/Tello%20User%20Manual%20v1.4.pdf) - User Manual of the Tello drone, providing information about the drone itself. 



## Steps: