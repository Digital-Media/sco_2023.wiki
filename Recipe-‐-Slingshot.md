![teaser](https://github.com/Digital-Media/sco_2023/assets/62445393/3d84b14a-de4f-498e-8ffa-8d65571f1b4e)

In this tutorial we will create a simple mixed reality slingshot game in Unity that also incorporates the geometry of the real world.

# Prerequisites

## Oculus Desktop App (Oculus Link)

Navigate to this [website](https://www.meta.com/at/en/quest/setup/) and click on "Download Now", the software is the same for all products.
The installation process should be straight forward, where at the end you will be requested to log into your Meta account or create one if you don't have one yet.

Then you can select your headset to directly set it up, but it could also be done later.
You have to choose how to connect the headset to the computer.
Link (cable) or Air Link (WLAN) both should be fine, but since the first method is often more reliable, it is recommended.
Just as a note, not all USB-ports can be used to connect the headset to the computer, so try different ones until you find one, where it works.
Finally, you test the connection to see if it is compatible and the speed is enough.
Although this last step is optional, you are strongly recommended to do it.

After installation, if you also have another OpenXR-Runtime installed, for example Steam VR, then maybe Oculus isn't set as active runtime.
If that's the case, then there likely is a blue bar at the top that hints you at the problem.
You can check and change it under `"Settings" > "General" > "OpenXR-Runtime"`.
If it is not active, then you can press the button to set it as active.
We now also have to allow execution of apps from unknown sources; therefore we enable it under `"Settings" > "General" > "Unknown Sources"`.

To get access to special developer features, we have to create a developer account, for which we have to [create an organization](https://developer.oculus.com/manage/organizations/create).
It's quite likely that you first have to verify yourself.
This can be done by either providing credit card information or enable two-factor authentication.
Unfortunately, only the SMS method is accepted as two-factor authentication method here.
After verification, again go to [create an organization](https://developer.oculus.com/manage/organizations/create).
There you can choose the name of your organization, which would be used when you distribute apps in the Meta Quest Store.
After you agreed to the "Developer Non-Disclosure Agreement", you can hit "Submit".

Now back in the Oculus Desktop App go to `"Settings" > "Beta" > "Restart Oculus"`.
After restarting navigate there again and then there should be a new option "Runtime-Features for Developers".
After enabling it, some more options appear from where we also enable "Passthrough via Oculus Link".

## Enable Developer Mode on Headset

This is required to be able to select the device and directly play in Unity.
Maybe it already is enabled, so if you want you can skip this for now and come back later if required.

You will be using the Meta Quest App on your smartphone that you also used for setup of the headset.
If you aren't using your own headset, the developer mode likely already is enabled or otherwise ask the owner to check and enable it.
You have to enable Bluetooth and the Location Services (GPS) to connect to the headset.
Then you can navigate to `"Menu" > "Devices" > "Select Device"`.
On the bottom select `"Headset-Settings" > "Developer Mode"` and enable "USB Debugging".

## Unity Hub and Unity Editor

Unity Hub is used for installing different versions of the Unity Editor.
This tutorial is using the version `2023.1.19f1` together with enabled "Android Build Support".

## Plugins from Unity Asset Store

The following plugins will be used.
If the main button says "Add to My Assets" then click it, if it says "Open in Unity" just leave the page open in the browser for now and come back to it later on.

* [Meta XR Core SDK](https://assetstore.unity.com/packages/tools/integration/meta-xr-core-sdk-269169)
* [Meta XR Interaction SDK](https://assetstore.unity.com/packages/tools/integration/meta-xr-interaction-sdk-264559)
* [Meta XR Interaction SDK OVR Integration](https://assetstore.unity.com/packages/tools/integration/meta-xr-interaction-sdk-ovr-integration-265014)

# Project Setup

## Unity Hub - New Project

In the Unity Hub click "New Project" and then select the right version at the top (`2023.1.19f1`).
Next, select "3D (URP) Core" as template, which you may have to download first.
Set a name and save location, and then hit "Create Project".

## Package Manager

After the project is ready, we want to import the plugins from the Asset Store.
Open the Package Manager through `"Window" > "Package Manager"`.
Change the view in the dropdown list from "Packages: In Project" to "Packages: My Assets".
If above in the section [Plugins from Unity Asset Store](#plugins-from-unity-asset-store) the button said "Open in Unity", then go through all of them now and click the button to add them to the list.
Then find `"Meta XR Core SDK"` in the list and click on "Install".
After installing there will be the following popup, where you just can click on "Don't send".

![Meta XR Core SDK popup after install](https://github.com/Digital-Media/sco_2023/assets/62445393/c6f57c53-6c27-459e-a1c9-360f73b415f1)

Next you will be promted to restart Unity, where we click on "Restart Editor".
After the project again is fully loaded, navigate to `"Meta XR Core SDK"` again, select the `"Samples"` tab and import the sample files.
Now find `"Meta XR Interaction SDK"` in the list and install it, followed by `"Meta XR Interaction SDK OVR Integration"`.

## Project Settings

Next, we open the project settings window through `"Edit" > "Project Settings"` and navigate to `"XR Plug-in Management"` at the end.
There we click on "Install XR Plugin Management" and wait until it has finished.
Then we enable "Oculus" for both `PC` and `Android`.
Now navigate to `"Oculus"` under `"XR Plug-in Management"`, go to the Android tab and make sure that under Target Devices there is a tick at your headset.

Finally, navigate to `"Oculus"` on the top level to access the project setup tool.
Likely there are some "Outstanding Issues" and "Recommended Items".
Just click on "Fix All" and then "Apply All".
Make sure to do this in both tabs (`PC` and `Android`).
Maybe new items will appear later on, so just keep in mind if something doesn't work try to navigate back here and see if there are new items that cause the problem.

## Build Settings

Open the build settings window through `"File" > "Build Settings"`, select Android and click on "Switch Platform".
Then enable "Development Build" for faster development.
Select your headset in the "Run Device" dropdown list.
If your device doesn't show up, click on "Refresh".
If it still doesn't show up, check if "Developer Mode" is enabled on the headset (see above at [Enable Developer Mode on Headset](#enable-developer-mode-on-headset)).

![build settings](https://github.com/Digital-Media/sco_2023/assets/62445393/f75abef2-dd34-483a-b8a1-c6309b3ed877)

# Camera Setup

At first, we have to setup the camera rig, so that the view adapts to our heads movement.
For this we search for `"OVR Camera Rig"` in the project browser.
Just make sure to switch the search space from "In Assets" to "All".
There likely are two prefabs in the search results, one is in `".../Editor/..."` and the other one in `".../Prefabs"`.
We want the second one, so just drag it into the scene and make sure to reset the position back to `0/0/0`.

![search results - ovr camera rig](https://github.com/Digital-Media/sco_2023/assets/62445393/f9469384-341a-4994-b02c-fd70bcfdc532)

When you scroll down in the Hierarchy window there are some settings we have to change in the "OVR Manager" script.
If you are using a Quest 3, you enable it at the "Target Devices".

![ovr manager - target devices](https://github.com/Digital-Media/sco_2023/assets/62445393/66a892dc-a9d0-4605-ad41-e0f4464e35e2)

In the "Tracking" section we switch the "Tracking Origin Type" to "Floor Level".

![ovr manager - tracking](https://github.com/Digital-Media/sco_2023/assets/62445393/6046a469-a3c4-4762-8fb3-30b6c38958e5)

At the "Quest Features" in the general tab, we switch "Hand Tracking Support" to "Controllers And Hands", and switch "Passthrough Support" to "Required" or "Supported".
If you later encounter any hand tracking issues, you can try to increase the "Hand Tracking Frequency", but for now we just stick to "LOW".

![ovr manager - quest features](https://github.com/Digital-Media/sco_2023/assets/62445393/d1303a3d-070f-473a-8bed-16397928cdb0)

Next, we enable passthrough at "Insight Passthrough", which will initialize passthrough at app startup.

![ovr manager - insight passthrough](https://github.com/Digital-Media/sco_2023/assets/62445393/d81b4f18-f24f-4397-a2a6-d901809c8bd3)

We have to attach one script to the "**OVRCameraRig**", to allow using the passthrough functionality.
In the project browser we search for `"OVRPassthroughLayer"`.
Again, there likely are two results where we just take the one that is located directly under `".../Scripts"` and drag it onto the "**OVRCameraRig**".

![search results - ovr passthrough layer](https://github.com/Digital-Media/sco_2023/assets/62445393/bf574ef7-c557-4ccd-9ad8-24e262dacf48)

Back in the Inspector, we just have to switch "Placement" to "Underlay" in the newly attached script.

![ovr camera rig - ovr passthrough layer](https://github.com/Digital-Media/sco_2023/assets/62445393/869e9b57-d582-48f2-b5b0-2467f1c8c016)

In the Hierarchy tab we now delete the "**Main Camera**" and the "**Global Volume**", since our "**OVRCameraRig**" already has a camera build into it.
Then, we expand it and navigate to `"OVRCameraRig" > "TrackingSpace" > "CenterEyeAnchor"` and in the Inspector change the "Background Type" to "Solid Color" and change "Background" to full transparancy (`0/0/0/0`).

![inspector - center eye anchor](https://github.com/Digital-Media/sco_2023/assets/62445393/9c2cdc58-31b2-4b9b-aa38-13d195a61ea4)

Finally, we create a simple cube by right clicking in the Hierarchy and selecting `"3D Object" > "Cube"`.

![hierarchy - camera setup](https://github.com/Digital-Media/sco_2023/assets/62445393/8e895518-7ec5-4a9d-89e1-0c0302757568)

In the Inspector we modify the transform a bit, so that the cube is in front of us and has a nice size.

![inspector - cube](https://github.com/Digital-Media/sco_2023/assets/62445393/6dfd9708-e577-49ce-b721-85e5565a10cc)

Now we can make a first test.
Just put on the headset and hit the play button.

We should see the cube floating in front of us.
The passthrough may fail to initialize and then you just get a black background.
In this case just open `"File" > "Build Settings"`, ensure your headset is selected, and then press "Build And Run".
This will compile the project and copy it to the headset.
The app will be started and now runs directly on the headset.
Now the passthrough should work, since the headset is operating in standalone mode.

# Hand Visuals Setup

Seeing a floating cube is fine, but we also want to see our hands.
So, let's tackle this task to be able to see our hands in the app.

In the Project browser we search for `"OVRHandPrefab"`, and make sure to pick the one located directly in `".../Prefabs"`.

![search results - ovr hand prefab](https://github.com/Digital-Media/sco_2023/assets/62445393/286eb58e-f7f8-4c8b-83f8-e33687122560)

We expand the "**OVRCameraRig**" and place two instances of the prefab, one under the "**LeftHandAnchor**" and the other one under the "**RightHandAnchor**".

![hierarchy - ovr hand prefab](https://github.com/Digital-Media/sco_2023/assets/62445393/bdb2c5ab-9711-468b-aec8-04f8b0a849c9)

Now we need to adapt some settings.
Select the added "**OVRHandPrefab**" under the "**LeftHandAnchor**", and in the Inspector under "OVR Skeleton" select "Enable Physics Capsules".
Finally, we have to disable some components, which are the "OVR Mesh", the "OVR Mesh Renderer", and the "Skinned Mesh Renderer".

![inspector - left ovr hand prefab](https://github.com/Digital-Media/sco_2023/assets/62445393/a44be056-ab12-45ef-890f-8c90e13022c9)

Next, we have to do the same for the right hand.
Therefore, select the "**OVRHandPrefab**" under the "**RightHandAnchor**", and in the Inspector we first switch every type where it notes "Left Hand" to "Right Hand".
Then under the "OVR Skeleton" we select "Enable Physics Capsules" and disable the same components as before ("OVR Mesh", "OVR Mesh Renderer", and "Skinned Mesh Renderer").

![inspector - right ovr hand prefab](https://github.com/Digital-Media/sco_2023/assets/62445393/219498c6-5a10-4795-af1a-171613e337b1)

Now we search for `"OVRInteraction"` in the Project browser and add it on the "**OVRCameraRig**" besides the "**TrackingSpace**".

![search results - ovr interaction](https://github.com/Digital-Media/sco_2023/assets/62445393/9c48e2bd-7866-4375-8c5f-e5933a5a6d17)

![hierarchy - ovr interaction](https://github.com/Digital-Media/sco_2023/assets/62445393/e023b9b4-db34-404b-be5c-061346a830cb)

Next, we search for `"OVRHands"` and add it on the previously added "**OVRInteraction**".

![search results - ovr hands](https://github.com/Digital-Media/sco_2023/assets/62445393/d19328fe-16ec-42df-b800-644558158647)

![hierarchy - ovr hands](https://github.com/Digital-Media/sco_2023/assets/62445393/9ef71f7e-c5b0-4e19-963a-49e0345057c5)

After saving the scene, we can hit play and now we see our hands in the game.

# Main Slingshot Implementation

Alright, now that the main stuff is setup, we can start with the main game.
Currently, we just can see our hands, but don't really do anything with them.
Let's change that by implementing a slingshot.

## Basic Setup

To keep the project organized, we start by creating a new folder called "_Scripts_" (right click on "_Assets_", then `"Create" > "Folder"`).
In the new folder we create a new "C# Script" and call it "_Slingshot_" (right click on "_Scripts_", then `"Create" > "C# Script"`).
Now edit the script by double clicking it.

![project browser - slingshot script](https://github.com/Digital-Media/sco_2023/assets/62445393/84763c67-f4af-4aef-a784-e45d36a749f5)

First, we need a reference to our hands, so we start by creating two fields for it.
Since we want to write good and clean code, we use private fields with the `"SerializeField"` attribute instead of just making it public.

```csharp
// Slingshot.cs
using Oculus.Interaction;
using UnityEngine;

public class Slingshot : MonoBehaviour {
    [SerializeField] private HandVisual leftHandVisual;
    [SerializeField] private HandVisual rightHandVisual;
}
```

After saving, we go back to Unity and create an empty GameObject (`right click > "Create Empty"`) and drag our custom "_Slingshot_" script onto it.

![hierarchy - slingshot](https://github.com/Digital-Media/sco_2023/assets/62445393/b06d7d88-1cf0-495b-8cd8-e278239fa050)

In the inspector we then drag the required objects into the fields, which are located in `"OCRCameraRig" > "OVRInteraction" > "OVRHands" > "LeftHand" > "HandVisualsLeft" > "OVRLeftHandVisual"` and the equivalent for the right hand.

![inspector - slingshot hands reference](https://github.com/Digital-Media/sco_2023/assets/62445393/7167c3a9-c2dd-485d-af6a-278718db9c45)

## Slingshot Visual

Now we build a simple slingshot representation.
For this we right click on the "**Slingshot**" object and create a cylinder (`"3D Object" > "Cylinder"`).
Next, we create an empty GameObject as "**SpawnOrigin**" (`"Create Empty"`), which will come in handy later.
Finally, we create a sphere in the "**SpawnOrigin**" (`"3D Object" > "Sphere"`).

![hierarchy - slingshot visual](https://github.com/Digital-Media/sco_2023/assets/62445393/2ba85fcf-9f37-43f6-81b0-15197bd7a516)

Now we go through the newly created objects and adapt the settings.
For our two 3D objects we can remove the collider components as we don't need them.
Apart from that we just change the positions and scales.

![inspector - cylinder](https://github.com/Digital-Media/sco_2023/assets/62445393/b3fa5dd8-8d49-4a37-8832-6494b00bef5b)

![inspector - spawn origin](https://github.com/Digital-Media/sco_2023/assets/62445393/3f0f9996-72c3-4ef9-a12a-e42d2694964e)

![inspector - sphere](https://github.com/Digital-Media/sco_2023/assets/62445393/eb773546-4137-4603-ab8d-95d6c68c62df)

Since we need access to the objects, we go back to our custom "_Slingshot_" script and add two lines as follows.

```csharp
// Slingshot.cs
using Oculus.Interaction;
using UnityEngine;

public class Slingshot : MonoBehaviour {
    [SerializeField] private HandVisual leftHandVisual;
    [SerializeField] private HandVisual rightHandVisual;

    [SerializeField] private Transform spawnOrigin;
    [SerializeField] private Transform spawnHandle;
}
```

After saving, back in Unity we select our "**Slingshot**" object and drag the objects into the respective fields.

![inspector - slingshot visual objects reference](https://github.com/Digital-Media/sco_2023/assets/62445393/cd7ad8e2-1c71-4f9e-b8bb-51b9a63bc2d1)

For testing, we want the slingshot to follow our left hand.
So we add the Update method into our script, where we update the position and rotation of the slingshot according to our left hand.

```csharp
// Slingshot.cs
using Oculus.Interaction;
using UnityEngine;

public class Slingshot : MonoBehaviour {
    [SerializeField] private HandVisual leftHandVisual;
    [SerializeField] private HandVisual rightHandVisual;

    [SerializeField] private Transform spawnOrigin;
    [SerializeField] private Transform spawnHandle;


    private void Update() {
        Transform leftHandTransform = leftHandVisual.GetTransformByHandJointId(Oculus.Interaction.Input.HandJointId.HandWristRoot);

        Vector3 targetPosition = leftHandTransform.position + leftHandTransform.right * -0.08f + leftHandTransform.up * 0.04f;
        Quaternion targetRotation = leftHandTransform.rotation * Quaternion.Euler(-90f, 20f, 0f);

        transform.position = targetPosition;
        transform.rotation = targetRotation;
    }
}
```

After saving again, we can now press play and see how the slingshot follows our hand.

## Move To Hand When Grabbing

Ok, a following slingshot is fine, but it's more intuitive if it is only following, when our hand is closed.
So we just have to encapsulate our code in the Update method with an if statement.
There we check if we are currently pressing `"Button.One"` with `"Controller.LHand"` and only then update the slingshot.
To be precise, `"Button.One"` isn't actually a closed hand but marks pinching the thumb and index finger together.
But since it's quite close and to keep this tutorial simple we will stick with it.

Furthermore, we don't want the slingshot to directly snap into our hand as soon as we close it, so we add a little bit of interpolation between the current orientation of the slingshot and the target orientation in our hand.
Since we have already separated the target calculation and the assignment, this is very easy to add.

```csharp
// Slingshot.cs
using Oculus.Interaction;
using UnityEngine;

public class Slingshot : MonoBehaviour {
    [SerializeField] private HandVisual leftHandVisual;
    [SerializeField] private HandVisual rightHandVisual;

    [SerializeField] private Transform spawnOrigin;
    [SerializeField] private Transform spawnHandle;


    private void Update() {
        if (OVRInput.Get(OVRInput.Button.One, OVRInput.Controller.LHand)) {
            Transform leftHandTransform = leftHandVisual.GetTransformByHandJointId(Oculus.Interaction.Input.HandJointId.HandWristRoot);

            Vector3 targetPosition = leftHandTransform.position + leftHandTransform.right * -0.08f + leftHandTransform.up * 0.04f;
            Quaternion targetRotation = leftHandTransform.rotation * Quaternion.Euler(-90f, 20f, 0f);

            transform.position = Vector3.Lerp(transform.position, targetPosition, 0.3f);
            transform.rotation = Quaternion.Slerp(transform.rotation, targetRotation, 0.3f);
        }
    }
}
```

Alright, another step done. So, we save it and hit play.

## Introduce Second Hand - Slingshot Pulling

In this part we want to add the ability for the right hand to pull back the sphere on top of the slingshot.
Like the previous step this should only be done as long as we hold the sphere in our fingers.
But this time we don't want the sphere to magically fly to our hand, it should be pulled away starting at the spawn origin.
When we let go, the sphere should move back to the origin.

So we get back to our slingshot script and add some more code.
At first, we need to create a variable `"handleGetsPulled"` to keep track if the sphere is currently being pulled.
Then we add some code at the end of the Update method.
Again, we are testing for `"Button.One"`, just with `"Controller.RHand"` this time.
Furthermore, we only want to know if we started or stopped pulling, that's why we use `"GetDown"` and `"GetUp"` instead of `"Get"` since these methods only trigger once.
Next, we add an if on our new variable to determine if the sphere should move to our hand or the origin.
After these steps you should have something like the following.

```csharp
// Slingshot.cs
using Oculus.Interaction;
using UnityEngine;

public class Slingshot : MonoBehaviour {
    [SerializeField] private HandVisual leftHandVisual;
    [SerializeField] private HandVisual rightHandVisual;

    [SerializeField] private Transform spawnOrigin;
    [SerializeField] private Transform spawnHandle;

    private bool handleGetsPulled = false;


    private void Update() {
        if (OVRInput.Get(OVRInput.Button.One, OVRInput.Controller.LHand)) {
            Transform leftHandTransform = leftHandVisual.GetTransformByHandJointId(Oculus.Interaction.Input.HandJointId.HandWristRoot);

            Vector3 targetPosition = leftHandTransform.position + leftHandTransform.right * -0.08f + leftHandTransform.up * 0.04f;
            Quaternion targetRotation = leftHandTransform.rotation * Quaternion.Euler(-90f, 20f, 0f);

            transform.position = Vector3.Lerp(transform.position, targetPosition, 0.3f);
            transform.rotation = Quaternion.Slerp(transform.rotation, targetRotation, 0.3f);
        }

        if (OVRInput.GetDown(OVRInput.Button.One, OVRInput.Controller.RHand)) {
            // check hand position and start pulling
        }
        else if (OVRInput.GetUp(OVRInput.Button.One, OVRInput.Controller.RHand)) {
            // release handle
        }

        if (handleGetsPulled) {
            // move to hand
        }
        else {
            // move to origin
        }
    }
}
```

Now let's start implementing the comments.

For starting to pull, we need a position where we want the sphere to be when pulled.
The middle between the tips of our index finger and the thumb seems good, so we get the position of the two fingertips and calculate the middle.
Then we calculate the distance between this position and the spawn origin.
We define a maximum allowed distance and then check if our calculated distance is smaller.
In that case we set `"handleGetsPulled"` to true.

For releasing the sphere, we only set `"handleGetsPulled"` to false.

Now we update the position, depending on whether we are pulling or not.
Again, we don't want the sphere to directly snap to the hand or the origin, so we use interpolation similar like we did before for the other hand.

After implementing these things, you should have a code like the following.

```csharp
// Slingshot.cs
using Oculus.Interaction;
using UnityEngine;

public class Slingshot : MonoBehaviour {
    [SerializeField] private HandVisual leftHandVisual;
    [SerializeField] private HandVisual rightHandVisual;

    [SerializeField] private Transform spawnOrigin;
    [SerializeField] private Transform spawnHandle;

    private bool handleGetsPulled = false;


    private void Update() {
        if (OVRInput.Get(OVRInput.Button.One, OVRInput.Controller.LHand)) {
            Transform leftHandTransform = leftHandVisual.GetTransformByHandJointId(Oculus.Interaction.Input.HandJointId.HandWristRoot);

            Vector3 targetPosition = leftHandTransform.position + leftHandTransform.right * -0.08f + leftHandTransform.up * 0.04f;
            Quaternion targetRotation = leftHandTransform.rotation * Quaternion.Euler(-90f, 20f, 0f);

            transform.position = Vector3.Lerp(transform.position, targetPosition, 0.3f);
            transform.rotation = Quaternion.Slerp(transform.rotation, targetRotation, 0.3f);
        }

        if (OVRInput.GetDown(OVRInput.Button.One, OVRInput.Controller.RHand)) {
            // check hand position and start pulling
            Vector3 rightHandIndexPosition = rightHandVisual.GetTransformByHandJointId(Oculus.Interaction.Input.HandJointId.HandIndexTip).position;
            Vector3 rightHandThumbPosition = rightHandVisual.GetTransformByHandJointId(Oculus.Interaction.Input.HandJointId.HandThumbTip).position;
            Vector3 grabPosition = Vector3.Lerp(rightHandIndexPosition, rightHandThumbPosition, 0.5f);

            const float maxGrabDistance = 0.05f;

            float grabDistance = Vector3.Distance(grabPosition, spawnOrigin.position);

            if (grabDistance <= maxGrabDistance) {
                handleGetsPulled = true;
            }
        }
        else if (OVRInput.GetUp(OVRInput.Button.One, OVRInput.Controller.RHand)) {
            // release handle
            handleGetsPulled = false;
        }

        if (handleGetsPulled) {
            // move to hand
            Vector3 rightHandIndexPosition = rightHandVisual.GetTransformByHandJointId(Oculus.Interaction.Input.HandJointId.HandIndexTip).position;
            Vector3 rightHandThumbPosition = rightHandVisual.GetTransformByHandJointId(Oculus.Interaction.Input.HandJointId.HandThumbTip).position;
            Vector3 grabPosition = Vector3.Lerp(rightHandIndexPosition, rightHandThumbPosition, 0.5f);

            spawnHandle.position = Vector3.Lerp(spawnHandle.position, grabPosition, 0.3f);
        }
        else {
            // move to origin
            spawnHandle.position = Vector3.Lerp(spawnHandle.position, spawnOrigin.position, 0.3f);
        }
    }
}
```

You know the drill, save it and hit play.

## Simple Rope

In the next step we want to add a rope between the sphere and the spawn origin.
To keep it simple we will use a basic "LineRenderer".

We start in Unity by creating a new folder "_Materials_" and in there a new material "_RopeMaterial_" (`right click > "Create" > "Material"`).
In the Inspector we will first change the material's shader to `"Universal Render Pipeline/Unlit"` and then change the color to a nice red (`"Base Map"`).

![inspector - rope material](https://github.com/Digital-Media/sco_2023/assets/62445393/4a2ca623-9961-4eae-8c68-190496d57369)

In the Hierarchy we select the "**Slingshot**" and in the Inspector we click on "Add Component", search for "LineRenderer", and attach it.
Then we change the "Width" from `"1.0"` to `"0.01"` and drag our "_RopeMaterial_" into the free slot in the "Materials" list.

![inspector - slingshot line renderer](https://github.com/Digital-Media/sco_2023/assets/62445393/e4c9dc4e-0b2c-499b-a023-0c6e878b42df)

Then we head back to our "_Slingshot_" script.
First, we create a new variable `"lineRenderer"` and then add the Awake method.
In there we set the `"lineRenderer"` and initialize the line's start and end position.
Finally, we also add the update of the positions at the end of the Update method.

```csharp
// Slingshot.cs
using Oculus.Interaction;
using UnityEngine;

public class Slingshot : MonoBehaviour {
    [SerializeField] private HandVisual leftHandVisual;
    [SerializeField] private HandVisual rightHandVisual;

    [SerializeField] private Transform spawnOrigin;
    [SerializeField] private Transform spawnHandle;

    private bool handleGetsPulled = false;
    private LineRenderer lineRenderer;


    private void Awake() {
        lineRenderer = GetComponent<LineRenderer>();
        lineRenderer.SetPosition(0, spawnOrigin.position);
        lineRenderer.SetPosition(1, spawnHandle.position);
    }

    private void Update() {
        if (OVRInput.Get(OVRInput.Button.One, OVRInput.Controller.LHand)) {
            Transform leftHandTransform = leftHandVisual.GetTransformByHandJointId(Oculus.Interaction.Input.HandJointId.HandWristRoot);

            Vector3 targetPosition = leftHandTransform.position + leftHandTransform.right * -0.08f + leftHandTransform.up * 0.04f;
            Quaternion targetRotation = leftHandTransform.rotation * Quaternion.Euler(-90f, 20f, 0f);

            transform.position = Vector3.Lerp(transform.position, targetPosition, 0.3f);
            transform.rotation = Quaternion.Slerp(transform.rotation, targetRotation, 0.3f);
        }

        if (OVRInput.GetDown(OVRInput.Button.One, OVRInput.Controller.RHand)) {
            // check hand position and start pulling
            Vector3 rightHandIndexPosition = rightHandVisual.GetTransformByHandJointId(Oculus.Interaction.Input.HandJointId.HandIndexTip).position;
            Vector3 rightHandThumbPosition = rightHandVisual.GetTransformByHandJointId(Oculus.Interaction.Input.HandJointId.HandThumbTip).position;
            Vector3 grabPosition = Vector3.Lerp(rightHandIndexPosition, rightHandThumbPosition, 0.5f);

            const float maxGrabDistance = 0.05f;

            float grabDistance = Vector3.Distance(grabPosition, spawnOrigin.position);

            if (grabDistance <= maxGrabDistance) {
                handleGetsPulled = true;
            }
        }
        else if (OVRInput.GetUp(OVRInput.Button.One, OVRInput.Controller.RHand)) {
            // release handle
            handleGetsPulled = false;
        }

        if (handleGetsPulled) {
            // move to hand
            Vector3 rightHandIndexPosition = rightHandVisual.GetTransformByHandJointId(Oculus.Interaction.Input.HandJointId.HandIndexTip).position;
            Vector3 rightHandThumbPosition = rightHandVisual.GetTransformByHandJointId(Oculus.Interaction.Input.HandJointId.HandThumbTip).position;
            Vector3 grabPosition = Vector3.Lerp(rightHandIndexPosition, rightHandThumbPosition, 0.5f);

            spawnHandle.position = Vector3.Lerp(spawnHandle.position, grabPosition, 0.3f);
        }
        else {
            // move to origin
            spawnHandle.position = Vector3.Lerp(spawnHandle.position, spawnOrigin.position, 0.3f);
        }

        lineRenderer.SetPosition(0, spawnOrigin.position);
        lineRenderer.SetPosition(1, spawnHandle.position);
    }
}
```

And then it's time for another test.

## Throwing The Rock

We start by creating a new script "_Projectile_" in our "_Scripts_" folder.
Then double click it to edit.

For this script we want to destroy the object after a certain amount of time, so that it doesn't remain in the world forever although we can't even see it anymore.
We define the time before the object gets destroyed and set it to a default value of `10` seconds.
Then we just add a variable to keep track of the time already existing and increase it in the Update method.
When the time reaches our defined limit, we just destroy the object.

```csharp
// Projectile.cs
using UnityEngine;

public class Projectile : MonoBehaviour {
    [SerializeField] private float timeBeforeDestroy = 10f;

    private float currentTime = 0f;


    private void Update() {
        currentTime += Time.deltaTime;

        if (currentTime > timeBeforeDestroy) {
            Destroy(gameObject);
        }
    }
}
```

Back in Unity, we create a new sphere in the Hierarchy (`right click > "3D Object" > "Sphere"`), call it "**Projectile**", and select it.
In the Inspector make sure to reset the position to `0/0/0` and set the scale to `"0.02"`.
This time we want the collider component, but we have to adapt the radius to `"0.01"`.
Then we add a Rigidbody component (`"Add Component" > "Rigidbody"`) and change the "Collision Detection" to "Continuous".
Finally, we add our "_Projectile_" script to the object.

![inspector - projectile](https://github.com/Digital-Media/sco_2023/assets/62445393/3afa3260-5649-46df-a686-7f7341705767)

Now we create a folder "_Prefabs_" and drag our "**Projectile**" object from the Hierarchy into this folder.
Then we delete the object from the Hierarchy.

![project browser - projectile prefab](https://github.com/Digital-Media/sco_2023/assets/62445393/811a3150-b46c-4670-b1ef-b46e35706385)

We briefly go back to our "_Slingshot_" script and add a new variable `"projectilePrefab"`.

```csharp
// Slingshot.cs
using Oculus.Interaction;
using UnityEngine;

public class Slingshot : MonoBehaviour {
    [SerializeField] private HandVisual leftHandVisual;
    [SerializeField] private HandVisual rightHandVisual;

    [SerializeField] private Transform spawnOrigin;
    [SerializeField] private Transform spawnHandle;

    [SerializeField] private Projectile projectilePrefab;

    private bool handleGetsPulled = false;
    private LineRenderer lineRenderer;


    private void Awake() {
        lineRenderer = GetComponent<LineRenderer>();
        lineRenderer.SetPosition(0, spawnOrigin.position);
        lineRenderer.SetPosition(1, spawnHandle.position);
    }

    private void Update() {
        if (OVRInput.Get(OVRInput.Button.One, OVRInput.Controller.LHand)) {
            Transform leftHandTransform = leftHandVisual.GetTransformByHandJointId(Oculus.Interaction.Input.HandJointId.HandWristRoot);

            Vector3 targetPosition = leftHandTransform.position + leftHandTransform.right * -0.08f + leftHandTransform.up * 0.04f;
            Quaternion targetRotation = leftHandTransform.rotation * Quaternion.Euler(-90f, 20f, 0f);

            transform.position = Vector3.Lerp(transform.position, targetPosition, 0.3f);
            transform.rotation = Quaternion.Slerp(transform.rotation, targetRotation, 0.3f);
        }

        if (OVRInput.GetDown(OVRInput.Button.One, OVRInput.Controller.RHand)) {
            // check hand position and start pulling
            Vector3 rightHandIndexPosition = rightHandVisual.GetTransformByHandJointId(Oculus.Interaction.Input.HandJointId.HandIndexTip).position;
            Vector3 rightHandThumbPosition = rightHandVisual.GetTransformByHandJointId(Oculus.Interaction.Input.HandJointId.HandThumbTip).position;
            Vector3 grabPosition = Vector3.Lerp(rightHandIndexPosition, rightHandThumbPosition, 0.5f);

            const float maxGrabDistance = 0.05f;

            float grabDistance = Vector3.Distance(grabPosition, spawnOrigin.position);

            if (grabDistance <= maxGrabDistance) {
                handleGetsPulled = true;
            }
        }
        else if (OVRInput.GetUp(OVRInput.Button.One, OVRInput.Controller.RHand)) {
            // release handle
            handleGetsPulled = false;
        }

        if (handleGetsPulled) {
            // move to hand
            Vector3 rightHandIndexPosition = rightHandVisual.GetTransformByHandJointId(Oculus.Interaction.Input.HandJointId.HandIndexTip).position;
            Vector3 rightHandThumbPosition = rightHandVisual.GetTransformByHandJointId(Oculus.Interaction.Input.HandJointId.HandThumbTip).position;
            Vector3 grabPosition = Vector3.Lerp(rightHandIndexPosition, rightHandThumbPosition, 0.5f);

            spawnHandle.position = Vector3.Lerp(spawnHandle.position, grabPosition, 0.3f);
        }
        else {
            // move to origin
            spawnHandle.position = Vector3.Lerp(spawnHandle.position, spawnOrigin.position, 0.3f);
        }

        lineRenderer.SetPosition(0, spawnOrigin.position);
        lineRenderer.SetPosition(1, spawnHandle.position);
    }
}
```

After saving, back in Unity we select the "**Slingshot**" and drag the "**Projectile**" from the "_Prefabs_" folder into the new field.

![inspector - slingshot projectile prefab](https://github.com/Digital-Media/sco_2023/assets/62445393/0719fdcf-dee1-4702-a178-318fd5fc1624)

Now we go to the "_Projectile_" script and add a public method `"ShootProjectile"` that will be called whenever we want to do exactly that.

```csharp
// Projectile.cs
using UnityEngine;

public class Projectile : MonoBehaviour {
    [SerializeField] private float timeBeforeDestroy = 10f;

    private float currentTime = 0f;


    private void Update() {
        currentTime += Time.deltaTime;

        if (currentTime > timeBeforeDestroy) {
            Destroy(gameObject);
        }
    }


    public void ShootProjectile(Vector3 position, Vector3 direction, float force) {
        Rigidbody rigidbody = GetComponent<Rigidbody>();
        rigidbody.position = position;
        rigidbody.AddForce(direction.normalized * force, ForceMode.VelocityChange);
    }
}
```

Then we continue in the "_Slingshot_" script.
We first create a method `"ShootProjectile"` at the end, which will create a new projectile and then send it off.
Next, we call this method in the Update method where we are checking for release, but only if we were pulling the sphere before.
Finally, you should have something like this.

```csharp
// Slingshot.cs
using Oculus.Interaction;
using UnityEngine;

public class Slingshot : MonoBehaviour {
    [SerializeField] private HandVisual leftHandVisual;
    [SerializeField] private HandVisual rightHandVisual;

    [SerializeField] private Transform spawnOrigin;
    [SerializeField] private Transform spawnHandle;

    [SerializeField] private Projectile projectilePrefab;

    private bool handleGetsPulled = false;
    private LineRenderer lineRenderer;


    private void Awake() {
        lineRenderer = GetComponent<LineRenderer>();
        lineRenderer.SetPosition(0, spawnOrigin.position);
        lineRenderer.SetPosition(1, spawnHandle.position);
    }

    private void Update() {
        if (OVRInput.Get(OVRInput.Button.One, OVRInput.Controller.LHand)) {
            Transform leftHandTransform = leftHandVisual.GetTransformByHandJointId(Oculus.Interaction.Input.HandJointId.HandWristRoot);

            Vector3 targetPosition = leftHandTransform.position + leftHandTransform.right * -0.08f + leftHandTransform.up * 0.04f;
            Quaternion targetRotation = leftHandTransform.rotation * Quaternion.Euler(-90f, 20f, 0f);

            transform.position = Vector3.Lerp(transform.position, targetPosition, 0.3f);
            transform.rotation = Quaternion.Slerp(transform.rotation, targetRotation, 0.3f);
        }

        if (OVRInput.GetDown(OVRInput.Button.One, OVRInput.Controller.RHand)) {
            // check hand position and start pulling
            Vector3 rightHandIndexPosition = rightHandVisual.GetTransformByHandJointId(Oculus.Interaction.Input.HandJointId.HandIndexTip).position;
            Vector3 rightHandThumbPosition = rightHandVisual.GetTransformByHandJointId(Oculus.Interaction.Input.HandJointId.HandThumbTip).position;
            Vector3 grabPosition = Vector3.Lerp(rightHandIndexPosition, rightHandThumbPosition, 0.5f);

            const float maxGrabDistance = 0.05f;

            float grabDistance = Vector3.Distance(grabPosition, spawnOrigin.position);

            if (grabDistance <= maxGrabDistance) {
                handleGetsPulled = true;
            }
        }
        else if (OVRInput.GetUp(OVRInput.Button.One, OVRInput.Controller.RHand)) {
            // release handle
            if (handleGetsPulled) {
                ShootProjectile();
            }

            handleGetsPulled = false;
        }

        if (handleGetsPulled) {
            // move to hand
            Vector3 rightHandIndexPosition = rightHandVisual.GetTransformByHandJointId(Oculus.Interaction.Input.HandJointId.HandIndexTip).position;
            Vector3 rightHandThumbPosition = rightHandVisual.GetTransformByHandJointId(Oculus.Interaction.Input.HandJointId.HandThumbTip).position;
            Vector3 grabPosition = Vector3.Lerp(rightHandIndexPosition, rightHandThumbPosition, 0.5f);

            spawnHandle.position = Vector3.Lerp(spawnHandle.position, grabPosition, 0.3f);
        }
        else {
            // move to origin
            spawnHandle.position = Vector3.Lerp(spawnHandle.position, spawnOrigin.position, 0.3f);
        }

        lineRenderer.SetPosition(0, spawnOrigin.position);
        lineRenderer.SetPosition(1, spawnHandle.position);
    }


    private void ShootProjectile() {
        Projectile projectile = Instantiate(projectilePrefab);

        Vector3 position = spawnHandle.position;
        Vector3 direction = spawnOrigin.position - spawnHandle.position;
        float force = 30f * direction.magnitude;

        projectile.ShootProjectile(position, direction, force);
    }
}
```

One more time, save it and hit play.

## Interactions With Real World

When we let the game run, we can see the passthrough video stream.
But it feels a bit off that the projectiles just go through everything, in other words, they don't land on the table.
This will be the next step, to include an interaction with the real world.

At first, we need to adapt the "**OVRCameraRig**" again.
After selecting, in the Inspector we change a few things in the "OVR Manager".
In the "Tracking" section we change the "Tracking Origin Type" to "Stage".

![revisited ovr manager - tracking](https://github.com/Digital-Media/sco_2023/assets/62445393/2e720167-4449-47a3-a58b-1704639278db)

Then at the "Quest Features" we set "Anchor Support" to "Enabled" and "Scene Support" to "Required".

![revisited ovr manager - quest features](https://github.com/Digital-Media/sco_2023/assets/62445393/371b01be-39eb-4a58-be45-3d62e43cd51f)

And in "Permission Requests On Startup" we enable "Scene".

![revisited ovr manager - permission requests](https://github.com/Digital-Media/sco_2023/assets/62445393/b2bf47a0-4491-44f8-9405-3c721051f54f)

Next, we search for `"OVRSceneManager"` in the Project browser and drag it into the Hierarchy.

![search results - ovr scene manager](https://github.com/Digital-Media/sco_2023/assets/62445393/697cb6d0-4a47-4258-aeba-e3277bee9b91)

![hierarchy - ovr scene manager](https://github.com/Digital-Media/sco_2023/assets/62445393/c73fa795-858a-40e4-86bc-043b2e17ee84)

In the Inspector we can see that the "**OVR Scene Manager**" is expecting a "Plane Prefab" and a "Volume Prefab".
We will just use the prefabs from the samples as a base and modify them.
First, we search for `"PlaneMesh"`, select it, and then clear the search term with the `'x'`.
This will automatically navigate to the right folder, where we also can find the "Volume".
We select both prefabs ("PlaneMesh" and "Volume"), hit `Ctrl+C` to copy, navigate to our own "_Prefabs_" folder, select it, and hit `Ctrl+V` to paste a copy in there.

![search results - plane mesh](https://github.com/Digital-Media/sco_2023/assets/62445393/16fca030-47ed-45bd-9fa4-e1108bbe4d12)

![project browser - plane mesh and volume prefabs original](https://github.com/Digital-Media/sco_2023/assets/62445393/1b888a03-e83b-4f05-a555-2cbe1531d224)

![project browser - plane mesh and volume prefabs copy](https://github.com/Digital-Media/sco_2023/assets/62445393/700849c2-64c5-403b-ab8e-4ec64b9d652f)

Now we can edit the prefabs to fit our needs, which basically is an additional collider.
So we start with the "**PlaneMesh**" and double click it.

We create a new GameObject in the "**Parent**" object (`right click > "Create Empty"`) and call it "**Collider**".
Select it and in the Inspector make sure that the position is at `0/0/0`.
Then click on "Add Component" and search for "Box Collider".
In the new collider at "Size" we just set Z to `"0.01"`.
Now we just delete the axis objects ("**X**", "**Y**", "**Z**") from the Hierarchy since we don't need them.

![plane mesh prefab inspector](https://github.com/Digital-Media/sco_2023/assets/62445393/97029de2-f776-4a6f-b998-8a62a4db6bc0)

![plane mesh prefab hierarchy](https://github.com/Digital-Media/sco_2023/assets/62445393/16e9bca4-5210-4391-a71e-d39d45a849bd)

Next, we handle the "**Volume**" in a similar way.
Double click it in the Project browser.
This time we already have a fitting object under the "**Parent**" object, so we just select it ("**Mesh**").
Again, we add a "Box Collider" , but leave it as is, don't adjust the "Size".
At last, delete the "**Pivot**" object from the Hierarchy, including its children.

![volume prefab inspector](https://github.com/Digital-Media/sco_2023/assets/62445393/369d02eb-f1e1-404e-be77-540674845071)

![volume prefab hierarchy](https://github.com/Digital-Media/sco_2023/assets/62445393/43f36103-5bfa-4cb5-a2c3-d08db8b3eaf7)

Now we go back to the main scene by clicking the small left arrow in the Hierarchy window or on `"Scenes"` in the Scene window.
Back there we select the "**OVRSceneManager**" and drag our modified prefabs into the two intended fields ("**Plane Prefab**" and "**Volume Prefab**").

![inspector - ovr scene manager](https://github.com/Digital-Media/sco_2023/assets/62445393/d901a209-3351-47be-ba04-37e7246d95ea)

Finally, we save the scene and hit play.
If you haven't already setup your room, it won't work directly in the Unity Editor over Oculus Link.
To solve this problem, just do a normal "Build And Run", to compile everything, copy it to the headset, and let it run there.
This way, you can access the room setup process.
After you once setup the room, you can also directly play in Unity again.

Alright, then we have reached the end of this tutorial.
All that remains is to experiment a bit more on your own and have fun.