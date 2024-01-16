# Intro
## Requirements

- Meta Quest 2 or newer with Developer Mode activated.
- Working connection between Headset and PC via Link Cable (see https://www.meta.com/de-de/help/quest/articles/headsets-and-accessories/oculus-link/set-up-link/).
- Godot 4.x installed, download it here: https://godotengine.org/download/ (I am using version 4.2)
- Android Studio and Open JDK17 installed for exporting the project (see https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_android.html for requirements)
- Basic familiarity with the Godot Engine and GDScript is beneficial.
- Tape measure, (squared) paper, pen for measuring and sketching the room

## Prerequisites

- Download two hand models (`left_hand.glb` and `right_hand.glb`) which we will later use for hand tracking from this repo: https://github.com/JoeLudwig/xrsandbox/tree/master/projects/xrsandbox/assets/models/valve_hand_models

## Why Godot?

Godot is an open-source game engine that is free to use and is famous for being lightweight and having a small executable size. The basic setup for a XR game can be done in less than 2 minutes and doesn't require 3rd party plugins or assets. I find the setup process for Unity to be very tedious because of the large amount of plugins and APIs for XR development. In my experience there is always some problem popping up when setting up a project.
Additionally Godot is just great for tinkering around with ideas because of its straight forward node-based system and the easy-to-use scripting language GDScript (which is syntax-wise VERY similar to Python).

# Setup

## Setting up the project

Start the Godot Engine, now the Project Manager should open. Click on `New`. Select a Project Path and Project Name of your choice, the `Forward+` Renderer is fine for our purposes. Click on `Create & Edit`. Now the Engine opens.

![1_create_project](https://github.com/Digital-Media/sco_2023/assets/63262458/e81ba276-8156-4e4d-982a-abab3e5d3a2a)

Go into `Project->Project Settings`. Under `XR` click on `OpenXR`. Set `Enabled` to true. Click on `Shaders` and set `Enabled` to true. On the bottom right of the `Project Settings` window click on `Save & Restart`, now the Engine restarts and applies the changes.

![2_enable_open_xr](https://github.com/Digital-Media/sco_2023/assets/63262458/abad2981-0a6f-4fba-b093-78c5fb007c5e)

In the `Scene` view, click on `Create Node3D` to create the root note. Select the Node3D node and click on the `+` icon. Now you can search for `"XROrigin3D"` and add the node. Under the `XROrigin3D` node add a `XRCamera3D` node. Now the most basic setup is done. You can try to start the game. If everything is setup correctly you should be able to look around and see the floor we added before.

![3_create_xr_origin](https://github.com/Digital-Media/sco_2023/assets/63262458/dff82ed3-37b3-45e5-ac42-07c2709f8567)

Attach a script to your root node. I called it `Main`. Add the following code into the script. This tries to find an OpenXR instance, in our case the Meta Quest, then V-Sync is disabled and the device is used as a viewport.

```GDScript
extends Node3D

var xr_interface: XRInterface

func _ready():
    xr_interface = XRServer.find_interface("OpenXR")
    if xr_interface and xr_interface.is_initialized():
        print("OpenXR initialized successfully")

        # Turn off v-sync!
        DisplayServer.window_set_vsync_mode(DisplayServer.VSYNC_DISABLED)

        # Change our main viewport to output to the HMD
        get_viewport().use_xr = true
    else:
        print("OpenXR not initialized, please check if your headset is connected")
```

## Adding Hand Tracking

Create two `OpenXRHand` nodes. The `OpenXRHand` nodes automatically receive the information from the headsets handtracking information. Click on the first `OpenXRHand` node and set `Hand` to `"Left"`, do the same for the second one but set its `Hand` property to `"Right"`.

Create a new folder `models` in the file system and drag and drop `right_hand.glb` and `left_hand.glb` in there. When they are finished importing, drag `left_hand.glb` onto the left-hand OpenXRHand node, do the same with `right_hand.glb` and the right-hand OpenXRHand node. Now right-click on the newly added nodes and activate `Editable Children`. This exposes their subchildren - You should now see a `Skeleton3D` node. Assign each `OpenXRHand` node its respective `Skeleton3D` node under the option `Hand Skeleton`.

![6_add_open_xr_hand](https://github.com/Digital-Media/sco_2023/assets/63262458/f3cb61ef-a6af-430f-922d-2e625eb62209)

Now start the game. If handtracking is activated on your Meta Quest, you should see the hand models properly tracked to your hand movement. Nice job!

# Creating the virtual version of the room

## Measuring the room

Now we need to step out of the virutal world for a second. Get your tape measure and start measuring your room (or your entire apartment if you are really motivated).

![weapons_of_choice](https://github.com/Digital-Media/sco_2023/assets/63262458/bd9f422f-fcc6-47fc-a0eb-99d9583bdbee)

Measure all the walls and all of your furniture. To be able to memorize everything get your piece of paper and make a floor plan with all the widths and lengths. This should be pretty accurate as you want to have a 1:1 representation of your room. Also write down your wall height and your furniture heights.

![floorplan](https://github.com/Digital-Media/sco_2023/assets/63262458/0bb7348f-ea13-49c0-ae14-c3f2b8a120f2)

## Blocking out the room in Godot

Once all measurements have been done and we have our floor plan ready we can go back into the Godot Editor. Start building the geometry for your room based on your floor plan. I used simple `MeshInstance3D` nodes for that but if you want to add some physics based objects to interact with into your game, you can add colliders to the meshes.

You will need to calculate the placement of your wall and furniture objects based on their sizes, but with basic middle-school geometry knowledge this should be no problem.

This is what my result looks like:

![image](https://github.com/Digital-Media/sco_2023/assets/63262458/5fa640c8-4aeb-4ab3-bb3f-67439af52dbd)

You can see that I structured my meshes a little bit. You can create simple `Node3D` nodes to group your meshes. I also added a `SpotLight3D` light, but you can add whatever you want.

You can already add some textures or materials to the walls and the floor to theme it a little bit.

## Set your origin

Now you need to set your origin which is the starting point in your game. The starting point has to be the same in the real world as in the virtual world. If this is not the case the position in the virutal world doesn't correspond to your position in the physical world and everything will be off. Get your tape and mark a spot on your floor with it. This will be your origin point. Get your tape measure and determine the position of your origin. Now you have to set the position of your `XROrigin3D` node to this exact position.

Sometimes when starting the game, our position doesn't match the origin or we want to recenter our origin. This is why we have to make a small adjustment to our `Main` script.

We have to listen for the `pose_recentered` signal that our `XRInterface` emits when the player presses the Oculus button for 2 seconds or when a reset is triggered in the menu. Connect to the signal in the `_ready` function.

```GDScript
xr_interface.pose_recentered.connect(_recenter_requested)
```
Now add a `_recenter_requested` method which is called whenever the signal is received.

```GDScript
func _recenter_requested() -> void:
	XRServer.center_on_hmd(XRServer.RESET_BUT_KEEP_TILT, true)
```

Your `Main` script should now look something like this:

```GDScript
extends Node3D

var xr_interface: XRInterface

func _ready():
	xr_interface = XRServer.find_interface("OpenXR")
	if xr_interface and xr_interface.is_initialized():
		print("OpenXR initialized successfully")
		xr_interface.pose_recentered.connect(_recenter_requested)

		# Turn off v-sync!
		DisplayServer.window_set_vsync_mode(DisplayServer.VSYNC_DISABLED)

		# Change our main viewport to output to the HMD
		get_viewport().use_xr = true
		
	else:
		print("OpenXR not initialized, please check if your headset is connected")

func _recenter_requested() -> void:
	XRServer.center_on_hmd(XRServer.RESET_BUT_KEEP_TILT, true)
```

## Running the game (wirelessly)

Let's try out if our virtual room is perfectly mapped to the real world. For this it is we have two options:

1. Exporting the project as a native application and run it directly on our Quest.
2. Running the game via AirLink.

You can choose one of these options.

### 1. Running the game on the Meta Quest

For running the game directly on the Meta Quest we have to export it to Android.

Go to `Editor->Manage Export Templates` and click on `Download and install`. This downloads all necessary Export Templates.

After the the Export Templates are finished downloading go to `Project->Install Android Build Template..`. A confirmation popup will open up. Click on `Install`.

Access the `AssetLib` and search for `Godot OpenXR Vendors`. Download the library and click on `Install` in the popup. The vendors plugin needs to be enabled before the export settings become accessible. Open Project and select `Project Settings..`. Go to the `Plugins` tab. Enable the `GodotOpenXRVendors` plugin.

![xr_enable_vendors_plugin](https://github.com/Digital-Media/sco_2023/assets/63262458/d10724bf-a1aa-4d31-b36f-733022839717)

Now we can go to the Export Settings in `Project->Export`. Click on `Add..`.

Maybe you encounter this error in the Export settings: "A valid android SDK path is required in Editor settings". To tackle this problem, go to `Editor->Editor Settings->Android` and add your Android SDK Path, which can be found in `"C:/Users/youruser/appdata/Local/Android/Sdk"`

The last step is to create a export preset for our Quest Device.
Open `Project` and select `Export..`. Click on `Add..` and select `Android`. Next change the name of the export preset for the device you're setting this up for, say `Meta Quest` and enable `Use Gradle Build`. Also make sure to enable `Runnable` for using one-click deploy. Under `XR Feature` change the `XR Mode` to `OpenXR`.

![android_meta_quest](https://github.com/Digital-Media/sco_2023/assets/63262458/7ba79e06-184b-4188-9304-f1162d788ccc)

Scroll to the bottom of the list and you'll find additional Meta XR Features. Set `Hand Tracking` to optional, this enables us to use hand tracking in our application.

Now we can run the project with remote debug. The cool thing is, that everything is now executed on the headset instead of the computer. This means, we can unplug our USB cable from the Headset and go around freely.

![7_run_via_remote_debug](https://github.com/Digital-Media/sco_2023/assets/63262458/6178a59d-051b-429e-9aea-8b0a37fb0f15)

### 2. Running the game via AirLink

This is pretty straight forward and as you have already established a connection with QuestLink this should be done really quickly. Make sure that your computer and your Meta Quest are connected to the same network. Now go to the quick settings on your Quest device, go to "Quest Link" and enable "Use Arilink". Your computer should now show up as a device. Now all there is left to do is to connect and to start the game in Godot.

### Recentering

Yay! It works. Your view should now look similar to mine:

https://github.com/Digital-Media/sco_2023/assets/63262458/fdbb1863-9324-4304-aebf-ccd31032462b

But wait.. the real world position is not correctly mapped to our virtual position. This is where our previous origin positioning comes in handy. Put your headset on the floor on the spot that you previously marked with your tape.

Now it depends if you are connected via AirLink or Remote Debug. If you are connected via Remote Debug just keep the Oculus Button pressed for a while. This should trigger the recentering.

![oculus_button](https://github.com/Digital-Media/sco_2023/assets/63262458/2563c98f-5309-41ff-82b9-4cdd0c118fc9)

If you are connected with AirLink you have to press the Oculus Button before you put the headset on the marked spot and click the "Reset view" button in the AirLink menu. Now put the headset on the marked spot and press any button.

![image](https://github.com/Digital-Media/sco_2023/assets/63262458/f872fc4b-bd05-43bc-ae5e-74d395f0ed40)

If everything worked correctly your virtual world should be aligned with the real world. (Some minor offsets can't be avoided) Congrats!