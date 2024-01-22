# Before you start:

Download Oculus software

[https://www.meta.com/at/en/quest/setup/](https://www.meta.com/at/en/quest/setup/)

![01 oculusdl](https://github.com/Digital-Media/sco_2023/assets/156300473/2c1f12f4-2989-4e30-a1c1-16b83fab1f48)




If you don’t have an account, create one otherwise log in.

* Connect your headset to your pc.
* Options are WIFI or cable, both should be fine.
* Go through the connection test, change connection if speed is too low.


## Create an developer account

[https://developer.oculus.com/](https://developer.oculus.com/)


It is necessary to do a verification, the two options available are to add a credit card or a two factor authentication.

## Oculus app:
Restart the app and enable the option “Runtime-Features for Developers”, afterwards enable “Passthrough via Oculus Link”.

Check  if the “Developer Mode” and  “USB Debugging” of the headset is enabled. This is a necessity to play in unity editor.

# Unity Setup:
This project is using unity version 2022.3.16f1

## Downloads from Unity Asset Store

Meta XR Core SDK: 

[https://assetstore.unity.com/packages/tools/integration/meta-xr-core-sdk-269169](https://assetstore.unity.com/packages/tools/integration/meta-xr-core-sdk-269169)

Meta XR Interaction SDK:

[https://assetstore.unity.com/packages/tools/integration/meta-xr-interaction-sdk-264559](https://assetstore.unity.com/packages/tools/integration/meta-xr-interaction-sdk-264559)


Meta XR Interaction SDK OVR Integration:

[https://assetstore.unity.com/packages/tools/integration/meta-xr-interaction-sdk-ovr-integration-265014](https://assetstore.unity.com/packages/tools/integration/meta-xr-interaction-sdk-ovr-integration-265014)


![02 Assetstoremetacore](https://github.com/Digital-Media/sco_2023/assets/156300473/61bd758b-0fee-4420-857b-af8f0287588f)


## Unity Project Setup:
* Create a new project in unity hub
* Select the  “3D (URP) Core” template, name it and create the project.

![03unityhubcreate](https://github.com/Digital-Media/sco_2023/assets/156300473/437f0dc9-d999-4e62-9858-b5b60a1aabd7)

## Unity Packages
In the editor open “Window > Package Manager” to import the previously downloaded Plugins in the tab “My Assets”

![04 unitypacketmanager](https://github.com/Digital-Media/sco_2023/assets/156300473/b93215f6-3beb-4f4e-8ff1-fdefee203e27)

* Add and install “Meta XR Core SDK” and restart unity
* After the restart,  go to“Meta XR Core SDK”  import sample files
* Add “Meta XR Interaction SDK” and “Meta XR Interaction SDK OVR Integration”

![05 unitypacketmanager2](https://github.com/Digital-Media/sco_2023/assets/156300473/baf29ee1-269f-447f-b414-c24dbdf28760)


## Unity Project Settings

Edit > Project Settings > XR Plugin Management
Click on “Install XR Plugin Management” to install

![06 unityprojectsettings](https://github.com/Digital-Media/sco_2023/assets/156300473/d3742f24-025b-4318-893d-4d0ed5101ca2)

Enable Oculus for PC & Android
Also add the headset you are using

![07 unityprojectsettings2](https://github.com/Digital-Media/sco_2023/assets/156300473/7815356c-b4b0-4e02-8f4d-8170a09f1454)

## Unity Build Settings:
* File > Build Settings switch Build Platform to Android and enable “Development Build”
* Check your headset if “Development Mode” is enabled select the device from the “Run Device” dropdown menu.

![08 unitybuildsettings](https://github.com/Digital-Media/sco_2023/assets/156300473/b023a502-094b-48fc-a321-e0fd6d5b14cc)

## Unity Game Scene & Camera Settings

* In your scene, delete the camera and Global Volume and add “OVR Camera Rig” in the project browser.
* The camera rig can be found in “ALL” assets in the prefabs folder.
* Place the rig into the scene and reset the position to 0/0/0.

![09 ovrrig](https://github.com/Digital-Media/sco_2023/assets/156300473/cd89a48f-8bb0-42f3-9ad9-6600bc50be1c)

In the  “OVR Manager” there are a few settings which need to be changed.
* Check the “Target Device” enable your headset
* Set “Tracking Origin Type” to Floor Level

![10 ovrmanager1](https://github.com/Digital-Media/sco_2023/assets/156300473/1a6245c1-4265-4201-8e5e-014414074190)

The General tab includes Quest features.
* Search for Hand Tracking change it to “Controllers And Hands”
* Next is the "Passthrough Support”, switch to “Required” or “Supported”
* “Hand Tracking Frequency” is set to “Low” by default, change it if you encounter lags or other problems.
* Also “Enable Passthrough” at “Insight Passthrough”

![11 questfeatures](https://github.com/Digital-Media/sco_2023/assets/156300473/9f19a5f4-97b5-4e34-9418-150f87c5b6fd)

* Get the “OVRPassthroughLayer” script, found in the project browser and add it onto the  “OVR Camera Rig”
* In the Inspector,  switch the Placement to “Underlay”

![12 ovrpassthroughlayer](https://github.com/Digital-Media/sco_2023/assets/156300473/961ad51a-b6fb-48c8-addd-2be8a2d6599a)

* Select  “OVRCameraRig” > “TrackingSpace” > “CenterEyeAnchor”> “Environment”, change the “Background Type” to “Solid Color” 
* Set “Background” to full transparency (0/0/0/0) in the inspector.

![13 centereyeanchor](https://github.com/Digital-Media/sco_2023/assets/156300473/c3881080-251f-4551-8c88-ad31ece48cec)

If there are errors and warnings go to Project settings -> Oculus
Press “Fix All” and “Apply All” 

![14 apply   fix](https://github.com/Digital-Media/sco_2023/assets/156300473/5d72dd7c-a3bd-45a1-b24a-65f7124ef945)

## Unity Display Hands:

* Get the “OVRHandPrefab” from the prefabs folder
* Add them to the “OVR Camera Rig” under “Left Hand Anchor” & “Right Hand Anchor”
* Check the settings of the  “OVRHandPrefab” for each hand, go to “OVR Skeleton” and enable “Enable Physics Capsule”.

![15 handsprefabs](https://github.com/Digital-Media/sco_2023/assets/156300473/5c91c00f-aba3-4e01-ac8e-92846f2cf488)

Afterwards Disable “OVR Mesh”, “OVR Mesh Renderer”, and “Skinned Mesh Renderer”

Don’t forget to change the hand type to display the right hand.

![16 handsprefabshierarchy](https://github.com/Digital-Media/sco_2023/assets/156300473/22ddbbed-f1ec-4fb4-9913-3eba817d028c)

![17 handprefabInspector](https://github.com/Digital-Media/sco_2023/assets/156300473/a984fec8-93da-424a-902a-0ade190a309a)

# Unity The Game

For this project i chose a simple “Hit the target with a ball” game.
For grabbing a ball the gesture pinch was used, release the pinch and the ball will be thrown.
A table for the balls was added, the balls themselves and three targets which you need to aim at and hit them. If the player hits a target, the target will change its color.

Scripts, materials and prefabs are located in the created folder scripts, mats and prefabs.

![18 newfolders](https://github.com/Digital-Media/sco_2023/assets/156300473/1b3d5ffc-7367-40fd-ab7b-9f5a3f689225)

For the project we made prefabs consisting of primitive objects.
A table (cubes) to contain the balls, the targets (cubes) and the balls (sphere)

Add in total six materials, two for the table and the targets and one for the ball.
The target will change color if you hit them.

## Scripts:

For this project it was decided to create three scripts:

* Ball Logic script:

Is mainly to deactivate gravity when grabbed, add force to throw and destroy the object after a certain distance.

![19 ballLogic](https://github.com/Digital-Media/sco_2023/assets/156300473/b47ec11f-d403-4f2f-bece-332a6edf11b6)

* Target script:

For changing the color when hit,  activating and deactivating the collision for a brief time after a hit using a Coroutine and change the color back when the target is available again.

![20 targetlogic](https://github.com/Digital-Media/sco_2023/assets/156300473/6f2375b9-7303-45d4-9f45-995be0750193)

* Game Manager:

Responsoble for respawning the balls, drawing the LineRenderer to help aim and the general interaction between the player and the ball.

![21 GameManager](https://github.com/Digital-Media/sco_2023/assets/156300473/c063fd80-f8c6-43f7-9575-caf621aebfc9)

Place the GameManager script in your scene, add BallLogic to the throwables and the Target script belongs on the targets.

![22 fin](https://github.com/Digital-Media/sco_2023/assets/156300473/d8f24b4d-5c8f-4960-b253-01f7346cbdad)


Now the simple game is complete and you can try to hit your targets.

