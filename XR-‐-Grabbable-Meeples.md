In this project we will create a XR application in which you can move objects using handtracking.

# What you need:
Unity Hub and Unity installed -> https://unity.com/download
Visual Studio 2022 (Community edition is already enough) -> https://visualstudio.microsoft.com/downloads/
Ocolus Quest 3 (it will probably work for the quest 2 too)
A cable to connect the Quest 3 with your computer, should be included with the Quest 3.

# General tips and info:
- If anything in unity while installing or building the project takes longer than 5 minutes, kill it and restart unity. You can let it run for hours, but it will get nowhere.
- The packages which you install might also not be loaded correctly or in the wrong order. Try to reload with the reload icon and/or restart unity. Why this is an issue is unknown...
- This project is made in january 2024 with Unity Hub version 3.6.1 and with unity version: 2023.1.19f1 and Visual Studio 2022 version 17.7.6.

# Set up Meta Quest 3:
- Create a meta developer account.
- Download the Meta Quest App: https://play.google.com/store/apps/details?id=com.oculus.twilight&pli=1 or https://apps.apple.com/us/app/meta-quest/id1366478176
- Log in with your meta developer account.
- Turn on the Quest 3 and follow along the setup steps.
- Go back to the app and add a new device (either on the home page or go to menu -> devices -> Add new Device) and select the Quest 3 (or different if you have another kind).
- Follow along the steps, you do not need to add any payment details and you do want to have hand and bodytracking enabled.
- After you finished the app, continue following the steps of the headset.
- Finally, double check on the quest 3, that in Library -> Settings -> Movement Tracking you have the Hand and Bodytracking turned on.

# Set up Visual Studio Development:
- Open your Visual Studio Installer

![visualStudioInstaller](https://github.com/Digital-Media/sco_2023/assets/115147867/9f785760-aade-4831-9429-8265b099ab22)

- Click Modify
- Select Game Development with Unity, all of the other options are not needed (it does not hurt to have them, they do not affect anything).

![VisualStudioInstallerSelectUnity](https://github.com/Digital-Media/sco_2023/assets/115147867/69bd602f-626f-4895-ad50-60b13c0f0aaa)

? If you want you can go to Installation Locations to change where you want to store the installation.

![visualStudioInstaller3](https://github.com/Digital-Media/sco_2023/assets/115147867/26521da2-6cdf-46e2-a2dd-801e8773d7c3)

- Just to be save, check under the Individual Component tab whether under Games and Graphics -> Unity Hub and Installation Details -> Game Development with Unity -> Unity Hub are both checked. Besides those you do not have to change anything. Also, here counts having more checked never hurts, but it should not be needed.

![visualStudioInstaller4](https://github.com/Digital-Media/sco_2023/assets/115147867/b79d9be1-9c96-4741-891a-aebe0cf2aa9c)

- Then simply install and make sure after it is installed to restart Visual Studio.

# Set up Unity Hub Development:
- Open Unity Hub
? You can click on Settings and change under Projects and/or Installs where you want to store your projects and unity installs.

![UnityHub0](https://github.com/Digital-Media/sco_2023/assets/115147867/6a6dfc68-9e50-44e6-8b3f-a67ba456425d)

- Go to Installs and click Install Editor
- You can either install 2023.1.19f1 or a newer version. The archieve of versions can be found here: https://unity.com/releases/editor/archive (clicking on archieve will provide you with the same link; The website will immeadetly open the version to install in the unity hub once you click Unity Hub, which is the easiest way to install it).

![UnityHub1](https://github.com/Digital-Media/sco_2023/assets/115147867/724e0ab2-0b29-4b25-aaeb-1937fc826451)

- Make sure to select Android Build Support, OpenJDK and Android SDK & NDK Tools.

![UnityHub2](https://github.com/Digital-Media/sco_2023/assets/115147867/5840f76b-0492-4a13-95c4-c7034202b612)

- Click continue and install.
- Once it is installs restart unity and unity hub just to be sure.

# Set up Project:
- Open Unity Hub
- Select Projects and click on New Project

![UnityHub3](https://github.com/Digital-Media/sco_2023/assets/115147867/b1942134-9136-449e-841a-7c29956ec981)

- Select your Editor Version, select 3D Core and unselect Connect to Unity Cloud. Give in your project name.
- Click Create Project

![UnityHub4](https://github.com/Digital-Media/sco_2023/assets/115147867/9be4faab-5662-4885-9f57-6ebf1083d7f1)

- Plug in the Quest 3 into your laptop and start it up

# Once Unity is opened:
- Go to Window -> Package Manager

![Unity1](https://github.com/Digital-Media/sco_2023/assets/115147867/9de264f8-e1a7-4064-a57a-0fde5d1fca17)

- Select Packages: Unity Registery
- Search for XR Interaction Toolkit and click install

![Unity2](https://github.com/Digital-Media/sco_2023/assets/115147867/e5a3bfe2-4922-4773-b012-9895ed9d8212)

- Do the same for Oculus XR Plugin

![Unity5](https://github.com/Digital-Media/sco_2023/assets/115147867/09448177-0275-4cce-811e-ea3072a698f7)

- Go to the website of "Meta XR All-in-One SDK", "Meta XR Core SDK", "Meta XR Interaction SDK OVR Integration" and "Meta XR Platform SDK" and add click Open in Unity and then install it: https://assetstore.unity.com/packages/tools/integration/meta-xr-core-sdk-269169, https://assetstore.unity.com/packages/tools/integration/meta-xr-interaction-sdk-ovr-integration-265014, https://assetstore.unity.com/packages/tools/integration/meta-xr-platform-sdk-262366, https://assetstore.unity.com/packages/tools/integration/meta-xr-all-in-one-sdk-269657
- For this boardgame example you could also inisall https://assetstore.unity.com/packages/3d/props/flatpoly-board-game-assets-85330, but you can also just use boxes or whatever you like.

- Open File -> Build Settings -> Android
- Click Add Open Scenes; Select Texture Compression ETC2 (GLES 3.0); Select Run Device Ocolus Quest 3 (if it is not in there make sure it is connected by cable and click refresh)
- Click Switch Platform

![Unity3](https://github.com/Digital-Media/sco_2023/assets/115147867/8e2ebf58-b4f3-47b7-aafb-3f60ea47da45)

- Click Player Settings (or go to Edit -> Project Settings); Select XR Plugin Management and click install. Then go to XR Plug-in Management

![oculus1](https://github.com/Digital-Media/sco_2023/assets/115147867/95f8186f-55cf-4838-a015-f7f3963f1d98)

- Go to Edit -> Project Settings -> XR Plug-in Management and click on android and select oculus and under the tab oculus select quest 3 (or different depending which quest version you use).

![oculus2](https://github.com/Digital-Media/sco_2023/assets/115147867/c5878a7e-eabf-4de3-9371-e69175c1368c)

- In Project Validation -> android click Fix All

![oculus3](https://github.com/Digital-Media/sco_2023/assets/115147867/0d903055-a240-4a12-8ff8-1306faeb599a)

- Under Oculus Also click on Fix All and Apply All

'Fun' Fact: This project is created while Meta has an ongoing bug. Therefore in the Project Validation tab of Project Settings, you will still see an error, which you can neglect. It does not impact the scope of this project.

![problems](https://github.com/Digital-Media/sco_2023/assets/115147867/2e8b2a4b-f6e5-4c7f-9397-51f85131c8f6)

# Set up the HandTracking:
- Delete the Main Camera, so you are left with only Directional Light
- In the project tab search for the OVRCameraRig.prefab and add it to the hierarchy.

![Unity4](https://github.com/Digital-Media/sco_2023/assets/115147867/cfed8742-e4f5-406d-887c-eefc4a9b2a9f)

- In the project tab search for OVRInteraction.prefab and add it to the hierachy under OVRCameraRig

![interaction1](https://github.com/Digital-Media/sco_2023/assets/115147867/06d66df7-c13c-42e9-aaa5-edfbbd7ad432)

- In the project tab search for OVRHands.prefab and add it to the hierachy under OVRInteraction

![interaction2](https://github.com/Digital-Media/sco_2023/assets/115147867/c9dde64e-fec6-40fb-82fc-96ad7b2b41af)

- In the project tab search for HandGrabInteractor.prefab and add it to the hierachy under OVRInteraction->...->HandInteractorsLeft and HandInteractorsRight. It should automatically adjust itself to the right and left hand, but you could check it to be save.

![interaction3](https://github.com/Digital-Media/sco_2023/assets/115147867/02b218bc-43ac-4700-8cab-0498e2f2781b)

- Select Quest 3 (or different if you have a different device)

![camera2](https://github.com/Digital-Media/sco_2023/assets/115147867/06ae30c1-7ed7-46c8-b700-791b8427e4bb)

- Change the tracking origin type to Floor Level
- Hands Tracking Support should be Controllers and Hands.
- Hand Tracking Version should be V2
- Concurrent Hands/Controllers en Render Model Support should be enabled
- Scene Support, Passthrough Support should be required

![camera3](https://github.com/Digital-Media/sco_2023/assets/115147867/c2e6e1c0-1e74-4bb3-8766-54a6e5057056)

- System Splash Screen Background should be Passthrough.
- Under Mixed Reality Capture -> Insight Passthrough -> Enable Passthrough should be checked.

![camera4](https://github.com/Digital-Media/sco_2023/assets/115147867/f31a459b-e985-4419-9959-e8c630824237)

- Add Component and add OVR Passthrough Layer. Set Placement to Underlay and set the Composition Depth to 1.

![camera5](https://github.com/Digital-Media/sco_2023/assets/115147867/66963d0b-1700-48a7-8faa-753fa6917c26)

Go in the Hierachy to OVRCameraRig -> TrackingSpace -> CenterEyeAnchor and set Clear Flags to Solid Color and select as a Background Black (Hexadecimal 000000)

![camera1](https://github.com/Digital-Media/sco_2023/assets/115147867/4bdeaca5-5d0c-492d-b6e8-b36da09db220)

- In the project tab search for the OVRSceneManager.prefab and add it to the hierarchy

![environment1](https://github.com/Digital-Media/sco_2023/assets/115147867/a45bd1cf-fc73-42a2-9815-9f749af520d3)

- Add an object, in this case mat_sand_big.prefab and name it Playfield.

![scene1](https://github.com/Digital-Media/sco_2023/assets/115147867/1c4994c5-d8f6-445c-bb86-68337f8dceb3)

- Under the Playfield you will add another object, in this case Meeple_B_purple.prefab and set the y position value of the object to '0.4'.

![scene2](https://github.com/Digital-Media/sco_2023/assets/115147867/48969d9a-2f35-46ca-8b04-dd5b1d97e1a2)

- Under the Playfield you will add another object, in this case space_circle_red.prefab and set the y position value of the object to '0.4'.

![scene3](https://github.com/Digital-Media/sco_2023/assets/115147867/b079033d-49bb-432d-a70e-4972425568d9)

- Go to the Playfield and make sure it has a Mesh Renderer, Rigidbody, Box Collider, Grabbable (script), Physics Grabbable (script) and Hand Grab Interactable (Script). Assign it in this order, so you do not have to manually assign the values RigidBody and Grabbable. (To be able to grab and move the playfield, it needs to have a rigidbody and a box collider).
- Set the RigidBody -> UseGravity to false
- Set the Box Collider -> Is Trigger to true
- Set on the Hand Grab Interactable script -> Supported Grab Types to Palm

![grabbable1](https://github.com/Digital-Media/sco_2023/assets/115147867/5d41ce53-1b19-4b94-b16a-745e7d7a8c99)

Fun Fact: An object will adapt to the gravity of its children too. So if you make an object, in this case the playfield, without gravity but with a meeple with gravity as a child component then the entire playfield will still fall down.

- Give the same objects to Meeple_B_purple as to the Playfield. Make sure it has a Mesh Renderer, Rigidbody, Box Collider, Grabbable (script), Physics Grabbable (script) and Hand Grab Interactable (Script). Set the RigidBody -> UseGravity to false. Set the Box Collider -> Is Trigger to true.
- Set on the Hand Grab Interactable script -> Supported Grab Types to Pinch

![grabbable3](https://github.com/Digital-Media/sco_2023/assets/115147867/f4910df3-740f-426f-8b9c-b39439b7d57c)

- Clone the Meeple_B_purple and change the mesh filter on the other. Give both of them a distinct name. In this case they are named Mees Pimpel (purple) and Co de Roodt (red). Move the red one out of the playfield, keep purple in the playfield.

![grabbable2](https://github.com/Digital-Media/sco_2023/assets/115147867/ce2e967f-fb16-45bd-9a65-c819e76922ef)
![grabbable4](https://github.com/Digital-Media/sco_2023/assets/115147867/df1acff8-fe75-44d1-9511-3c5e4ea85f2d)

- Scale the red meeple (Co de Roodt) and the playfield down to 0.1 so it is actually a reasonable size.

![last1](https://github.com/Digital-Media/sco_2023/assets/115147867/24650c73-47dc-4fb1-896f-f56dd177ab10)

- Go to the OVRCameraRig -> TrackingSpace and add to the LeftHandAnchor and the RightHandAnchor a OVRHandPrefab.prefab. Make sure to change the right hand to Hand Right.

![last2](https://github.com/Digital-Media/sco_2023/assets/115147867/a1de2250-97f5-4ab8-9a02-4802ef165d85)

- Go to File -> Build Settings -> Click Build And Run.

- You should now be able to move the playfield by grabbing and be able to move the meeples by pinching.\
# # 
https://github.com/Digital-Media/sco_2023/assets/115147867/36531bf0-a8ae-4109-98e5-2bced7a4e90a