For this project we will create a simple Unity AR application for Android that allows the user to throw virtual balls that will bounce off of planes detected via horizontal and vertical surfaces in their surroundings.

# Requirements

* A recent version of Unity (this guide uses 2022.3.15f1)
* A smartphone with developer mode enabled (this guide uses a Pixel 6, but other Android or Apple devices should also work)
* A cable that can connect the smartphone to the computer

# Setup

## 1. Install Unity
For this project, a version of Unity capable of using XR features is required. When installing, be sure to include modules for the relevant mobile device. We will be using Android.

![MobileModuleInstall](https://github.com/Digital-Media/sco_2023/assets/43254859/03967a79-429e-424b-8ade-094a6128d801)

## 2. Create an AR Unity Project
Next, you need to create your project by selecting a template. This project can be made relatively easily with either the 3D template or the AR template, but the latter takes care of several packages and project settings, so it is the suggested option.

![ARTemplate](https://github.com/Digital-Media/sco_2023/assets/43254859/d0a9d010-0f99-4b29-9460-579b54cdb52b)

## 3. Project Settings
Once your project is opened, you need to make sure that you have the necessary settings for your target device. Go to `Edit -> Project Settings -> XR Plug-in Management`. From there, select the third tab and check the `Google ARCore` box. If the tab does not exist or does not match the desired devices (i.e. Android), you may not have installed the appropriate modules in step 1.

![PluginManagement](https://github.com/Digital-Media/sco_2023/assets/43254859/cf99cb11-ad2d-4490-ac36-eeb234b4ff9a)

## 4. Packages
If you chose the AR project template, you should already have all the necessary XR packages. These are `OpenXR Plugin`, `Google ARCore XR Plugin`, and `AR Foundation`. If these are missing for whatever reason, install the above packages. In addition to these packages, you should also install the `Input System` package.

![InputPackage](https://github.com/Digital-Media/sco_2023/assets/43254859/6a9bb46d-e86f-431a-b386-b3e151d6c5c0)

# Creating the Scene
Start by creating a new scene or opening the SampleScene if you are using the AR template. In either case, the scene only requires a few objects: an AR Session Origin with an AR Camera as a child, and an AR Session. 

![HIerarchy](https://github.com/Digital-Media/sco_2023/assets/43254859/2409f3f4-a54c-4483-9f20-73853ce3e003)

If using the SampleScene, all of these objects should already be in the scene. If not, they can be added to the Hierarchy by right clicking it and selecting them from the `XR` options in the menu.

![XRDropdown](https://github.com/Digital-Media/sco_2023/assets/43254859/111ad1b4-df60-4a4f-9cea-686934c2f7b9)


The AR Session does not need to be changed from it's base settings in the SampleScene. 

![ARSession](https://github.com/Digital-Media/sco_2023/assets/43254859/b9efa15d-a76b-482e-b6b4-377566f4fb61)

The AR Camera only needs one minor change, which is to change its tag to `Main Camera`.

![CameraTag](https://github.com/Digital-Media/sco_2023/assets/43254859/931b5442-5b0b-4ffa-b8ca-d38ccba12862)
![ARCamera](https://github.com/Digital-Media/sco_2023/assets/43254859/93bf5d20-960a-4488-a0b6-5e9733105641)

The AR Session Origin may have several scripts added to it by default, but for this project, the only ones we need are the AR Session Origin script and the AR Plane Manager. Make sure that the Plane Manager is there or add it as a component if it is not. Set the `Detection Mode` to `Everything` to ensure that the program will detect both vertical and horizontal surfaces. 

# Creating Prefabs
First, we need a Plane Prefab, which will determine how detected surfaces are displayed. Right click on the Hierarchy and choose `XR -> AR Default Plane` from the drop-down. Drag the resulting object to the `Project` window to create a prefab out of it, then delete it from the hierarchy. Different settings can be changed in the prefab as desired, but the only important aspect for this project is that it has a Mesh Collider for the balls to interact with. When done, drag the prefab to the Plane Prefab in the AR Plane Manager in the AR Session Origin. At this point, if the project is built it should already be possible to detect planes and have them display on your device.

<img src="https://github.com/Digital-Media/sco_2023/assets/43254859/9b63c3c5-674c-454f-bd1f-5f2b40c3f6e3" width=540>

Next, we need the balls that will bounce on the planes. Following a similar procedure as the plane prefab, create a sphere in the scene hierarchy, drag it to the `Project` window to create a prefab, and then delete it from the scene. In the new prefab, set the scale to something small like 0.1 or 0.05, since the spheres are very large by default. Add Sphere Collider and Rigidbody components to the sphere. 

![Rigidbody](https://github.com/Digital-Media/sco_2023/assets/43254859/469d9746-8916-443a-982d-a827a01d64fa)

Since we want the balls to bounce, we also need to create a Physic Material. In the `Project` window, right click and select `Create -> Physic Material`. In the new material, change the `Bounciness` value to something between 0 and 1, and set `Bounce Combine` to `Maximum`. Values can later be adjusted to the desired effect.

![PhysicMat](https://github.com/Digital-Media/sco_2023/assets/43254859/e9e89458-bac0-424d-a436-59a8f74c639d)

# User Input
Now it is time to create the script that will allow the user to tap their screen to throw bouncy balls. Create a new C# script and add it to the AR Session Manager. In the script, add a public GameObject that will determine what type of object will be spawned when tapping the screen, and a private Camera which will be used to determine the position and direction from which the object will spawn. Enter the following code in the Start() and Update() methods.

![SpawnableManager](https://github.com/Digital-Media/sco_2023/assets/43254859/d6670109-f2a2-4f0e-aef7-af81fe376f21)

`Touchphase.Began` ensures that only one ball will be spawned per tap, and not one for every frame that the screen is touched. Then an object is instantiated at the camera's location, with a force of 200 in the direction that the camera is facing.

# Build 
Now that the project is ready to build, you need to make sure that it can be built on your mobile device. Go to `File -> Build Settings`, select your desired platform, and select `Switch Platform`. If the option is unavailable, it may be that you need to restart Unity after having installed the required modules or changed project settings. Make sure that your mobile device is connected to your computer via a cable, and select it from the `Run Device` drop-down. If the device does not appear, make sure that your device has developer mode enabled, and try clicking the refresh button. Instructions for enabling developer mode vary from device to device, so look up instructions for your specific model. 

![BuildDevice](https://github.com/Digital-Media/sco_2023/assets/43254859/a021a9c8-e596-48f6-9114-348b7476567e)

When ready, hit `Build and Run` and wait for the project to build.

# Results
If every stepped worked out, you should now be able to use your phone to look around your environment and tap the screen to throw balls at detected surfaces.

<img src="https://github.com/Digital-Media/sco_2023/assets/43254859/104b877c-3f20-4018-ae3f-3ffb8c55124a" width=540>
