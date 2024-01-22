# AR Slime Demo (Android)

## Project Description

A simple demo project which utilizes `Niantic Lightship SDK` for `automatic surface detection` and `navigation mesh` creation.

_You have to grant camera access on your smartphone for this demo to work._

Simply hold your smartphone and point it on a surface, preferably with a wall or corner for better detection results.
After the surface has been created you can see blue squares.
Touch with your finger on your smartphone on a square to send the agent (Slime) to the desired position.

**Features**
* Create a navigation mesh on most surfaces
* Navigate a friendly slime
* Change the skin of you slime via the settings menu

## Prerequisites

**Accounts**
* Free Niantic Lightship Developer Account - [Sign up here](https://lightship.dev/signin/create-account)

**Unity Version**
* `2022.3.15f1`

* Android Build Support
  * OpenJDK
  * Android SDK & NDK Tools

![ProjectModules](https://github.com/Digital-Media/sco_2023/assets/45767457/4fbd825d-24d5-4e08-a9dc-43f6a4c3aa2f)

**Asset Packs**
* Niantic Lightship (ARDK3.1) - https://lightship.dev/
* Models
  * Unity Asset Store Package [Kawaii Slimes](https://assetstore.unity.com/packages/3d/characters/creatures/kawaii-slimes-221172)

**IDE**
* Rider 2023.x.x (or any newer version)
  * _Please note that you may use any other IDE you are comfortable with_

## Installation Guides

### Niantic Lightship Account Setup

1. Sign in into your `Niantic Lightship Account` and create a `New Project`
2. Click on `Projects` and create a `New Project`
3. Change the project title from `Untitled` to `AR Slime Demo`
4. Copy and save the `API Key` for later use temporarily in a text editor of your choice

### AR Basic Setup

If anything changes in the future you might want to consider following the official [Niantic Lightship Documentation](https://lightship.dev/docs/ardk/setup/).

1. Create a new Unity `2022.3.15f1` project with the `3D (Core)` template selected and name it `AR Slime Demo`, uncheck `Unity Cloud` and click on the `Create Project` button

![CreateProject](https://github.com/Digital-Media/sco_2023/assets/45767457/18cf0be6-9e30-4aac-9938-967a52656781)

2. In your Unity project, open the `Package Manager` by selecting `Window > Package Manager`
   * From the plus menu on the left hand side in the Package Manager, select `Add package from git URL...`
   * Enter the git URL https://github.com/niantic-lightship/ardk-upm.git
   * Click `Yes` to activate the new `Input System Package` for AR Foundation 5.0 (if prompted)

![PackageManager](https://github.com/Digital-Media/sco_2023/assets/45767457/79e5754d-7a73-40f4-8e05-6c4c2b54c3f2)

3. Close the package manager 
4. In the top menu of Unity, select `Lightship > XR Plug-in Management` to navigate to the `XR Plug-in Management` menu 
5. In the `XR Plug-in Management` menu, select the platform `Android`, then check the checkbox labelled `Niantic Lightship SDK+ Google ARCore`
    * _Please note that in Unity version `2022.3.10f1` or above, you might see a benign error in the console at this point_
6. Close `Project Settings`
7. Open the `Lightship` settings by selecting `Lightship > Settings`
8. In the `Project Settings` window which just opened, paste your previously saved `API Key` into the `API Key` field under `Credentials`
9. Close `Project Settings`
10. Open the `Build Settings` window by selecting `File > Build Settings`
11. Select Android, then click `Switch Platform`
12. After the progress bar finishes, click `Player Settings`
13. Player Settings for Android
    * `Other Settings > Rendering` - Uncheck Auto `Graphics API`
    * `Other Settings > Rendering` - Remove `Vulkan` from the Graphics API list
    * `Other Settings > Minimum API Level` - Set the Minimum API Level to `Android 7.0 'Nougat' (API Level 24)`
    * `Other Settings > Scripting Backend` - Select `IL2CPP` from the drop-down, then enable both `ARMv7` and `ARM64`
14. Close `Project Settings`

### AR Project Setup

1. Rename the scene `SampleScene` to `MainScene`
2. Open the `MainScene`
3. Delete the `Main Camera` game object from the `Hierarchy` panel 
4. Right click in the `Hierarchy` panel and select `XR > AR Session`
    * Set the position to `0, 0, 0`
5. Right click in the Hierarchy panel and select `XR > XR Origin (Mobile AR)`
    * Set the position to `0, 0, 0`
6. Save the scene by pressing `Ctrl + S` on your keyboard

![Hierarchy1](https://github.com/Digital-Media/sco_2023/assets/45767457/a48cf0a2-df89-4d2b-9d08-2663446fb74a)

7. Navigate to `File > Build Settings`
8. Press `Add Open Scenes` button to add the current scene to the build settings
9. Close `Build Settings`

### AR NavMesh Setup
[ShadersAndMaterials Export](https://drive.google.com/file/d/1Fo_LCknvi_pWcd5AI_dv8FGJb99DNk6G/view?usp=sharing)
1. Create folder `Shaders`

Add shader `InvisibleMeshWithShadows`

```csharp
Shader "Unlit/InvisibleMeshWithShadows"
{
    Properties
    {
        _Shadowetensity ("Shadow Intensity", Range (0, 1)) = 0.6
    }
 
    SubShader
    {
 
        Tags {"Queue"="AlphaTest" }
 
        Pass
        {
            Tags {"LightMode" = "ForwardBase" }
            Cull Back
          

            Blend SrcAlpha OneMinusSrcAlpha
            CGPROGRAM
            #pragma vertex vert
            #pragma fragment frag
            #pragma multi_compile_fwdbase
 
            #include "UnityCG.cginc"
            #include "AutoLight.cginc"

            uniform float _Shadowetensity;
 
            struct v2f
            {
                float4 pos : SV_POSITION;  
                LIGHTING_COORDS(0,1)
            };
            v2f vert(appdata_base v)
            {
                v2f o;
                o.pos = UnityObjectToClipPos (v.vertex);
                TRANSFER_VERTEX_TO_FRAGMENT(o);
               
                return o;
            }
            fixed4 frag(v2f i) : COLOR
            {
                float attenuation = LIGHT_ATTENUATION(i);
                return fixed4(0,0,0,(1-attenuation)*_Shadowetensity);
            }
            ENDCG
        }
 
    }
    Fallback "VertexLit"
}
```

Add shader `Silhouette`

```csharp
Shader "Custom/Silhouette" { 
	Properties {
		_Color ("Main Color", Color) = (1.0,1.0,1.0,1.0)
		_MainTex ("Base (RGB)", 2D) = "white" { }    
	}
 
    SubShader {
		Pass {
			Name "GHOST"
			Cull Back
			ZWrite Off           
			ZTest GEqual

            //if you want to remove the over draw for overlapping items add this stencil buffer.
            Stencil {
                Ref 1
                Comp GEqual
                Pass Invert
            }
            
            Blend SrcAlpha OneMinusSrcAlpha
	       
            CGPROGRAM
            #pragma vertex vert
            #pragma fragment frag

            #include "UnityCG.cginc"
    
            struct appdata {
                float4 vertex : POSITION;
                float3 normal : NORMAL;
                float2 uv : TEXCOORD0;
            };
            
            struct v2f {
                float4 pos : POSITION;
                float4 color : COLOR;
                float2 uv : TEXCOORD0;
                
            };
            
            v2f vert(appdata v) {
                v2f o;
                o.pos = UnityObjectToClipPos(v.vertex);
                o.uv = v.uv;
                o.color = float4(1,1,1,1);
            
                return o;
            }

            sampler2D _MainTex;
            
            half4 frag(v2f i) :COLOR {
                //can make these uniforms if you want it controllable.
                //setting color to 0 will make them a back silhouette, above mixes there colors.
                //setting alpha to 0 will remove the effect 1 will be a solid mix.
                float _AlphaAmount = 0.4;
                float _ColorAmount = 0.05;

                float4 c = tex2D(_MainTex, i.uv)*_ColorAmount;
                c.a=_AlphaAmount;
               return c;
            }
            ENDCG
		}
 
		Pass {
			Name "BASE"
			ZWrite On
			ZTest LEqual
            
			Blend SrcAlpha OneMinusSrcAlpha
               
            //not sure why we need this to be x2 but it works otherwise the texture is too dark some sort of colorspace thing
			Material {
                 Diffuse (2,2,2,1)           
			}
			Lighting On
			SetTexture [_MainTex] {
				constantColor [_Color]
				Combine texture  * constant
			}
	
		}
	}
 
	Fallback "Diffuse"
}
```

2. Create folder `Materials`
    * Add material `InvisibleMeshWithShadowsMat`

```csharp
%YAML 1.1
%TAG !u! tag:unity3d.com,2011:
--- !u!21 &2100000
Material:
  serializedVersion: 8
  m_ObjectHideFlags: 0
  m_CorrespondingSourceObject: {fileID: 0}
  m_PrefabInstance: {fileID: 0}
  m_PrefabAsset: {fileID: 0}
  m_Name: InvisibleMeshWithShadowsMat
  m_Shader: {fileID: 4800000, guid: e9a4c4e1418b842fcbd3ef02ec087daa, type: 3}
  m_ValidKeywords: []
  m_InvalidKeywords: []
  m_LightmapFlags: 4
  m_EnableInstancingVariants: 0
  m_DoubleSidedGI: 0
  m_CustomRenderQueue: -1
  stringTagMap: {}
  disabledShaderPasses: []
  m_SavedProperties:
    serializedVersion: 3
    m_TexEnvs:
    - _BumpMap:
        m_Texture: {fileID: 0}
        m_Scale: {x: 1, y: 1}
        m_Offset: {x: 0, y: 0}
    - _DetailAlbedoMap:
        m_Texture: {fileID: 0}
        m_Scale: {x: 1, y: 1}
        m_Offset: {x: 0, y: 0}
    - _DetailMask:
        m_Texture: {fileID: 0}
        m_Scale: {x: 1, y: 1}
        m_Offset: {x: 0, y: 0}
    - _DetailNormalMap:
        m_Texture: {fileID: 0}
        m_Scale: {x: 1, y: 1}
        m_Offset: {x: 0, y: 0}
    - _EmissionMap:
        m_Texture: {fileID: 0}
        m_Scale: {x: 1, y: 1}
        m_Offset: {x: 0, y: 0}
    - _MainTex:
        m_Texture: {fileID: 0}
        m_Scale: {x: 1, y: 1}
        m_Offset: {x: 0, y: 0}
    - _MetallicGlossMap:
        m_Texture: {fileID: 0}
        m_Scale: {x: 1, y: 1}
        m_Offset: {x: 0, y: 0}
    - _OcclusionMap:
        m_Texture: {fileID: 0}
        m_Scale: {x: 1, y: 1}
        m_Offset: {x: 0, y: 0}
    - _ParallaxMap:
        m_Texture: {fileID: 0}
        m_Scale: {x: 1, y: 1}
        m_Offset: {x: 0, y: 0}
    m_Ints: []
    m_Floats:
    - _BumpScale: 1
    - _Cutoff: 0.5
    - _DetailNormalMapScale: 1
    - _DstBlend: 0
    - _GlossMapScale: 1
    - _Glossiness: 0.5
    - _GlossyReflections: 1
    - _Metallic: 0
    - _Mode: 0
    - _OcclusionStrength: 1
    - _Parallax: 0.02
    - _Shadowetensity: 0.6
    - _SmoothnessTextureChannel: 0
    - _SpecularHighlights: 1
    - _SrcBlend: 1
    - _UVSec: 0
    - _ZWrite: 1
    m_Colors:
    - _Color: {r: 1, g: 1, b: 1, a: 1}
    - _EmissionColor: {r: 0, g: 0, b: 0, a: 1}
  m_BuildTextureStacks: []
```

    * Add material `Silhouette`

```csharp
%YAML 1.1
%TAG !u! tag:unity3d.com,2011:
--- !u!21 &2100000
Material:
  serializedVersion: 8
  m_ObjectHideFlags: 0
  m_CorrespondingSourceObject: {fileID: 0}
  m_PrefabInstance: {fileID: 0}
  m_PrefabAsset: {fileID: 0}
  m_Name: Silhouette
  m_Shader: {fileID: 4800000, guid: 768fecefaff8747a19bf3daa524caab7, type: 3}
  m_ValidKeywords: []
  m_InvalidKeywords:
  - _ALPHAPREMULTIPLY_ON
  m_LightmapFlags: 4
  m_EnableInstancingVariants: 0
  m_DoubleSidedGI: 0
  m_CustomRenderQueue: -1
  stringTagMap: {}
  disabledShaderPasses: []
  m_SavedProperties:
    serializedVersion: 3
    m_TexEnvs:
    - _BumpMap:
        m_Texture: {fileID: 0}
        m_Scale: {x: 1, y: 1}
        m_Offset: {x: 0, y: 0}
    - _DetailAlbedoMap:
        m_Texture: {fileID: 0}
        m_Scale: {x: 1, y: 1}
        m_Offset: {x: 0, y: 0}
    - _DetailMask:
        m_Texture: {fileID: 0}
        m_Scale: {x: 1, y: 1}
        m_Offset: {x: 0, y: 0}
    - _DetailNormalMap:
        m_Texture: {fileID: 0}
        m_Scale: {x: 1, y: 1}
        m_Offset: {x: 0, y: 0}
    - _EmissionMap:
        m_Texture: {fileID: 0}
        m_Scale: {x: 1, y: 1}
        m_Offset: {x: 0, y: 0}
    - _MainTex:
        m_Texture: {fileID: 0}
        m_Scale: {x: 1, y: 1}
        m_Offset: {x: 0, y: 0}
    - _MetallicGlossMap:
        m_Texture: {fileID: 0}
        m_Scale: {x: 1, y: 1}
        m_Offset: {x: 0, y: 0}
    - _OcclusionMap:
        m_Texture: {fileID: 0}
        m_Scale: {x: 1, y: 1}
        m_Offset: {x: 0, y: 0}
    - _ParallaxMap:
        m_Texture: {fileID: 0}
        m_Scale: {x: 1, y: 1}
        m_Offset: {x: 0, y: 0}
    m_Ints: []
    m_Floats:
    - _BumpScale: 1
    - _Cutoff: 0.5
    - _DetailNormalMapScale: 1
    - _DstBlend: 10
    - _GlossMapScale: 1
    - _Glossiness: 0.5
    - _GlossyReflections: 1
    - _Metallic: 0
    - _Mode: 3
    - _OcclusionStrength: 1
    - _Parallax: 0.02
    - _SmoothnessTextureChannel: 0
    - _SpecularHighlights: 1
    - _SrcBlend: 1
    - _UVSec: 0
    - _ZWrite: 0
    m_Colors:
    - _Color: {r: 0, g: 0.8310709, b: 1, a: 0.3529412}
    - _EmissionColor: {r: 0, g: 0, b: 0, a: 1}
  m_BuildTextureStacks: []
```

3. Create an empty game object with the name `InvisibleMeshPrefab` and set the position to `0, 0, 0`
    * Add the component `Mesh Filter`
    * Add the component `Mesh Renderer`
      * Under Materials set `InvisibleMeshWithShadowsMat`
      * Under Lighting set `Cast Shadows` to `Off`
   * Add the component `Mesh Collider`

![InvisibleMeshPrefab](https://github.com/Digital-Media/sco_2023/assets/45767457/36ca5e60-d34d-4789-b896-5b739b3036e0)

4. Create folder `Prefabs`
5. Create a prefab from `InvisibleMeshPrefab` and add it into the `Prefabs` folder
6. Remove the original object from the scene
7. Create an empty game object under the `Camera Offset` object with the name `Meshing`

![Hierarchy4](https://github.com/Digital-Media/sco_2023/assets/45767457/a1823cba-d35f-4116-a7ca-f8faae3024ae)

8. Add the component `ARMeshManager`
    * Assign the previously created `InvisibleMeshPrefab` into `Mesh Prefab`

![Meshing](https://github.com/Digital-Media/sco_2023/assets/45767457/e8571e3b-b4e0-4b06-97bc-2d99c00969e0)

9. Create an empty game object with the name `LightshipNavMeshManager` and set the position to `0, 0, 0`
    * Add the component `Lightship Nav Mesh Manager`
      * Assign the `Main Camera` to `Camera`
      * Set the `Layer Mask` to `Default`
    * Add the component `Lightship Nav Mesh Renderer` which is used for visualising the navigation mesh (For development purposes only)
      * Assign the `LightshipNavMeshManager` to `Lightship Nav Mesh Manager`
      * Assign the Material `Silhouette` to `Material`
10. Save the scene by pressing `Ctrl + S` on your keyboard

![LightshipNavMeshManager](https://github.com/Digital-Media/sco_2023/assets/45767457/83a1937f-8133-46ac-b23b-14c07db70c4a)

![Hierarchy2](https://github.com/Digital-Media/sco_2023/assets/45767457/2929a2dd-b346-4f22-929f-c177ea62905a)

### AR NavMesh Agent Setup
1. Create a new folder called `Scripts`

![Assets1](https://github.com/Digital-Media/sco_2023/assets/45767457/a5024452-11d1-4f74-bdd2-cbd1d8402162)

2. Create a new Script `NavMeshAgentNavigator` in `Scripts` folder
    * Add the following content to the newly created script
```csharp
// NavMeshAgentNavigator.cs
using System.Collections;
using System.Collections.Generic;
using Niantic.Lightship.AR.NavigationMesh;
using UnityEngine;

public class NavMeshAgentNavigator : MonoBehaviour
{
    [Header("Agent Settings")]
    public float walkingSpeed = 3.0f;

    public float jumpDistance = 1;
    public int jumpPenalty = 2;

    public PathFindingBehaviour pathFindingBehaviour = PathFindingBehaviour.InterSurfacePreferResults;

    [Header("Scene References")]
    public LightshipNavMeshManager lightshipNavMeshManager;

    private enum AgentNavigationState
    {
        Paused,
        Idle,
        HasPath
    }

    private AgentNavigationState state = AgentNavigationState.Idle;
    private Path path = new(null, Path.Status.PathInvalid);

    private Coroutine actorMoveCoroutine;
    private Coroutine actorJumpCoroutine;

    private AgentConfiguration agentConfig;
    private LightshipNavMesh lightshipNavMesh;

    private bool agentReady;

    private IEnumerator Start()
    {
        agentConfig = new AgentConfiguration(jumpPenalty, jumpDistance, pathFindingBehaviour);

        yield return new WaitForSeconds(0.1f);
        lightshipNavMesh = lightshipNavMeshManager.LightshipNavMesh;
        agentReady = true;
    }

    private void Update()
    {
        if (!agentReady)
            return;

        switch (state)
        {
            case AgentNavigationState.Paused:
                break;

            case AgentNavigationState.Idle:
                StayOnNavMesh();
                break;

            case AgentNavigationState.HasPath:
                break;
        }
    }

    private void StopMoving()
    {
        if (actorMoveCoroutine != null)
            StopCoroutine(actorMoveCoroutine);
    }

    public void SetDestination(Vector3 destination)
    {
        StopMoving();

        if (lightshipNavMesh == null)
            return;

        lightshipNavMesh.FindNearestFreePosition(transform.position, out Vector3 startOnBoard);

        bool result = lightshipNavMesh.CalculatePath(startOnBoard, destination, agentConfig, out path);

        if (!result)
            state = AgentNavigationState.Idle;
        else
        {
            state = AgentNavigationState.HasPath;
            actorMoveCoroutine = StartCoroutine(Move(transform, path.Waypoints));
        }
    }

    private void StayOnNavMesh()
    {
        if (lightshipNavMesh == null || lightshipNavMesh.Area == 0)
            return;

        if (lightshipNavMesh.IsOnNavMesh(transform.position, 0.2f))
            return;

        List<Waypoint> pathToNavMesh = new();
        lightshipNavMesh.FindNearestFreePosition(transform.position, out Vector3 nearestPosition);

        pathToNavMesh.Add(new Waypoint
        (
            transform.position,
            Waypoint.MovementType.Walk,
            Utils.PositionToTile(transform.position, lightshipNavMesh.Settings.TileSize)
        ));

        pathToNavMesh.Add(new Waypoint
        (
            nearestPosition,
            Waypoint.MovementType.SurfaceEntry,
            Utils.PositionToTile(nearestPosition, lightshipNavMesh.Settings.TileSize)
        ));

        path = new Path(pathToNavMesh, Path.Status.PathComplete);
        actorMoveCoroutine = StartCoroutine(Move(transform, path.Waypoints));
        state = AgentNavigationState.HasPath;
    }

    private IEnumerator Move(Transform actor, IList<Waypoint> path)
    {
        Vector3 startPosition = actor.position;
        Quaternion startRotation = actor.rotation;
        float interval = 0.0f;
        int destIdx = 0;

        while (destIdx < path.Count)
        {
            Vector3 destination = path[destIdx].WorldPosition;

            //make sure the destination is on the mesh
            //LightshipNavMesh is an average height so can be under/over the mesh
            //the nav agent should always stand on the mesh, so using a ray cast to lift them up/down as they move.
            Vector3 from = destination + Vector3.up;
            Vector3 dir = Vector3.down;

            RaycastHit hit;

            if (Physics.Raycast(from, dir, out hit, 100, lightshipNavMesh.Settings.LayerMask))
            {
                destination = hit.point;
            }

            //do i need to jump or walk to the target point
            if (path[destIdx].Type == Waypoint.MovementType.SurfaceEntry)
            {
                yield return new WaitForSeconds(0.5f);

                actorJumpCoroutine = StartCoroutine
                (
                    Jump(actor, actor.position, destination)
                );

                yield return actorJumpCoroutine;

                actorJumpCoroutine = null;
                startPosition = actor.position;
                startRotation = actor.rotation;
            }
            else
            {
                //move on step towards target waypoint
                interval += Time.deltaTime * walkingSpeed;
                actor.position = Vector3.Lerp(startPosition, destination, interval);
            }

            //face the direction we are moving
            Vector3 lookRotationTarget = (destination - transform.position);

            //ignore up/down we dont want the creature leaning forward/backward.
            lookRotationTarget.y = 0.0f;
            lookRotationTarget = lookRotationTarget.normalized;

            //check for bad rotation
            if (lookRotationTarget != Vector3.zero)
                transform.rotation = Quaternion.Lerp(startRotation, Quaternion.LookRotation(lookRotationTarget),
                    interval);

            //have we reached our target position, if so go to the next waypoint
            if (Vector3.Distance(actor.position, destination) < 0.01f)
            {
                startPosition = actor.position;
                startRotation = actor.rotation;
                interval = 0;
                destIdx++;
            }

            yield return null;
        }

        actorMoveCoroutine = null;
        state = AgentNavigationState.Idle;
    }

    private IEnumerator Jump(Transform actor, Vector3 from, Vector3 to, float speed = 2.0f)
    {
        float interval = 0.0f;
        Quaternion startRotation = actor.rotation;
        float height = Mathf.Max(0.1f, Mathf.Abs(to.y - from.y));
        while (interval < 1.0f)
        {
            interval += Time.deltaTime * speed;
            Vector3 rotation = to - from;
            rotation = Vector3.ProjectOnPlane(rotation, Vector3.up).normalized;
            if (rotation != Vector3.zero)
                transform.rotation = Quaternion.Lerp(startRotation, Quaternion.LookRotation(rotation), interval);
            Vector3 p = Vector3.Lerp(from, to, interval);
            actor.position = new Vector3
            (
                p.x,
                -4.0f * height * interval * interval +
                4.0f * height * interval +
                Mathf.Lerp(from.y, to.y, interval),
                p.z
            );

            yield return null;
        }

        actor.position = to;
    }
}
```
3. Create a new Script `InputManager` in `Scripts` folder
    * Add the following content to the newly created script
```csharp
// InputManager.cs
using UnityEngine;

public class InputManager : MonoBehaviour
{
    [Header("Scene References")]
    public NavMeshAgentNavigator navMeshAgentNavigator;
    
    private void Update()
    {
        if (Input.touchCount > 0 && Input.GetTouch(0).phase == TouchPhase.Ended)
        {
            // Create ray from the camera and passing through the touch position
            Ray ray = Camera.main.ScreenPointToRay(Input.GetTouch(0).position);
            HandleTouchInput(ray);
        }

        if (Input.GetMouseButtonUp(0))
        {
            Ray ray = Camera.main.ScreenPointToRay(Input.mousePosition);
            HandleTouchInput(ray);
        }
    }

    private void HandleTouchInput(Ray ray)
    {
        RaycastHit hit;
        if (Physics.Raycast(ray, out hit) && !UnityEngine.EventSystems.EventSystem.current.IsPointerOverGameObject())
        {
            navMeshAgentNavigator.SetDestination(hit.point);
        }
    }
}
```
4. Create an empty game object with the name `NavMeshAgent` and set the position to `0, 0, 2`
    * Add the component `NavMeshAgentNavigator`
      * Assign the `LightshipNavMeshManager` to `Lightship Nav Mesh Manager`

![NavMeshAgent](https://github.com/Digital-Media/sco_2023/assets/45767457/2c61dbe0-5843-42af-8adf-bb6e403ee4f8)

5. Create a `Cube` as a child of `NavMeshAgent` with the name `Mesh` and set the `scale` to `0.1, 0.1, 0.1`
    * Remove the `Box Collider` component

![Mesh](https://github.com/Digital-Media/sco_2023/assets/45767457/fe5d3994-4d4d-474b-92cc-f656cfb52ea3)

6. Create a new material with the name `Nose` in `Materials` folder
    * Change to color to `#FF4949`
7. Create a `Cube` as a child of `Mesh` with the name `Nose`, set the `position` to `0, 0, 0.5` and the `scale` to `0.2, 0.2, 0.3`
    * Remove the `Box Collider` component
    * Assign the `Nose` material

![Nose](https://github.com/Digital-Media/sco_2023/assets/45767457/16bdf2b3-3a2d-4092-929e-c10c4de9ba9b)

![DemoAgent](https://github.com/Digital-Media/sco_2023/assets/45767457/9ec53130-6247-45a8-93cf-b55c114e56c2)

8. Create an empty game object with the name `- Managers -` and set the `position` to `0, 0, 0`
    * Add the component `Input Manager`
      * Assign the `NavMeshAgent` to `NavMeshAgentNavigator`

![Managers](https://github.com/Digital-Media/sco_2023/assets/45767457/94e31eb4-764a-47cb-b1ad-efb71d344899)

9. Create a `Cube` with the name `Floor`, set the `position` to `0, -1, 1.5` and the `scale` to `5, 0.1, 5`

![Floor](https://github.com/Digital-Media/sco_2023/assets/45767457/ab77f92d-4e27-4e4c-b9df-a6bee5f4beda)

10. In the `Hierarchy` right click and click on `UI > Canvas` to create an new UI Canvas and the EventSystem
11. Rearrange the game objects in the `Hierarchy` for a better overview

![Hierarchy3](https://github.com/Digital-Media/sco_2023/assets/45767457/93d11380-d4bd-4c19-b48e-455dbb74dae1)

12. Change the `XR Origin` `rotation` to `14.5, 0, 0` to be able to see the floor easier 
13. Press `Play` in Unity and check out the demo
    * _The NavMeshAgent should automatically place themself on the NavMesh and if you click on a random point on the screen / the NavMesh the NavMeshAgent should automatically move to the nearest possible point_
14. Save the scene by pressing `Ctrl + S` on your keyboard 
15. You might see some z-fighting if you want to fix this, just change the `Size` of the `Box Collider` of the `Floor` to `1, 1.01, 1`

![Scene](https://github.com/Digital-Media/sco_2023/assets/45767457/70180a42-b1c6-48b3-8efc-a9f58c699768)

16. Save the scene by pressing `Ctrl + S` on your keyboard 
17. You can now deploy it to your smartphone (Android) and try it out
    * _Be sure to disable or remove the `Floor` game object before deployment otherwise it might cover the screen_
18. You are now good to go and continue on your own or if you want to have a different character as well as UI interactions continue with the next section

## Prettify
1. Add the `Kawaii Slimes` asset pack to the project
2. Create folder `Plugins`
3. Move the folder `Kawaii Slimes` into `Plugins`
4. Copy Prefabs from `Kawaii Slimes Plugin`
    * Navigate to the `Plugins/Kawaii Slimes/Prefabs` folder in the Project panel.
    * Select all prefab files within the `Plugins/Kawaii Slimes/Prefabs` folder
    * Right-click on the selected prefabs and choose Copy
    * Navigate to the `Prefabs` folder in the Project panel and Paste the Prefabs here
5. Add `Animators` to Each `Slime Prefab`
    * In the `Prefabs` folder, select all the Kawaii Slime prefabs
    * In the `Inspector` panel, click on the `Add Component` button
    * Search for `Animator` and select it to add an Animator component to the prefabs
    * Now set the `Controller` to `Slime` and the `Avatar` to `Slime_AnimAvatar`

![PrefabSelection](https://github.com/Digital-Media/sco_2023/assets/45767457/2400975c-0c2a-4c7c-98bd-88ba49ef4bdc)

6. In the `Hierarchy` panel, select the `Canvas` game object
    * Right-click on `Canvas` and navigate to `UI > Raw Image` to create a new Raw Image under the Canvas
    * With the `Raw Image` selected, go to the `Inspector` panel
    * Rename the `Raw Image` to `UI Menu Open Button`
    * In the `Rect Transform` component, click on the `Anchor Preset` button and select the `top-right` anchor preset to set the Raw Image's anchor to the top right corner
    * Position the `Raw Image` in the `Top Right Corner`
    * With the `Raw Image` still selected in the `Hierarchy` panel, click on the `Add Component` button in the `Inspector` panel
    * Search for `Button` and select it to add a `Button component` to the `Raw Image`
    * If you have a `Icon` that you want to use for the Button you can set it as the `Texture` in the Raw Image

![UIMenuOpenButton](https://github.com/Digital-Media/sco_2023/assets/45767457/50ea297b-926d-44ba-965b-087df4b9aedc)

7. In the `Hierarchy` panel, right-click on the Canvas game object and navigate to `UI > Image` to create a new image
    * Rename the newly created image to `UI Menu Container`
8. Right-click on the UI Menu Container image in the `Hierarchy` and go to `UI > Image` to add another image as a child
9. Rename this child image to Menu Background
10. Adjust the alpha value of the `UI Menu Container` to 130 for semi-transparency and set the color to `black`
11. Select the `Menu Background` in the `Hierarchy` and in the `Inspector` panel, set the color to a `dark gray`
12. Set Anchor for `UI Menu Container` and `Menu Background` to `Stretch`
13. For the `UI Menu Container` set `Left`, `Right`, `Top`, and `Bottom` fields all to `0` under the Rect Transform component

![UIMenuContainer](https://github.com/Digital-Media/sco_2023/assets/45767457/0c1cc5d2-b3be-4fbe-89da-e8b52f89bd4c)

14. For the `Menu Background` set `Left`, `Right`, `Top`, and `Bottom` fields all to `100` under the Rect Transform component

![MenuBackground](https://github.com/Digital-Media/sco_2023/assets/45767457/c59a5e34-d3b1-4cee-a74f-c8064f475eab)

15. Select the `Menu Background` in the `Hierarchy` panel
16. Right-click on it and navigate to `UI > Text - TextMeshPro` to create a new Text Mesh Pro text object (move the created TextMesh Pro Folder to the Plugins Folder)
17. Rename this new object to `Menu Title`
18. Right-click on the `Menu Background` again and go to `UI > Dropdown - TextMeshPro`
19. Rename this new object to `Menu Dropdown`
20. Right-click on the `Menu Background` and select `UI > Raw Image`
21. Rename this new `Raw Image` to `Slime Preview`
22. Right-click on the `Menu Background` and choose `UI > Button`
23. Rename the new button to `Continue Button`
24. Customize these `UI elements` to how you want them to look

![Menu1](https://github.com/Digital-Media/sco_2023/assets/45767457/7d033012-6ac9-4d7d-9fb6-52e90a917abf)

25. Select the `Continue Button` in the `Hierarchy` panel
26. In the `Inspector` panel, scroll down to the Button component where you'll find the `OnClick()` event section
27. Click the `+` button to add a new event
28. Drag the `UI Menu Container` from the `Hierarchy panel` and drop it into the object field of the newly created event
29. In the function dropdown (No Function selected by default), navigate to `GameObject > SetActive`
30. Leave the checkbox next to the function set to `false`

![ButtonEvent](https://github.com/Digital-Media/sco_2023/assets/45767457/e25992e9-a7a9-4769-818a-1a4ff9745ec0)

31. Select the `UI Menu Open Button` in the `Hierarchy` panel and do the same as you did for the Continue Button but set the checkbox to true
32. In the Unity Project panel, right-click in the Assets directory - select `Create > Folder` and name this new folder `Textures`
33. Navigate into the `Textures` folder you just created
34. Right-click within the folder, select `Create > Render Texture`
35. A new render texture will be created in the `Textures` folder rename it to `Slime Preview Texture`
36. Assign this `Texture` to the `Slime Preview Image` in the `Menu Background`
37. Select the `UI Menu Container` in the `Hierarchy` panel
38. Right-click on it and choose `Create Empty` to create a new empty GameObject
39. With the new empty GameObject selected, in the `Inspector` panel, right-click on the `Rect Transform` component and select `Remove Component` to remove it
40. Rename this GameObject to `Preview Slime Box`
41. With `Preview Slime Box` selected, right-click on it and choose `3D Object > Cube` to create a new cube
42. Rename this cube to `Wall` and adjust its position and scale to serve as a wall
43. Create another cube following the same steps and rename it to `Floor`
44. Right-click on `Preview Slime Box` and choose `Camera` to add a new camera to this GameObject
45. Rename the camera as needed
46. Assign the `Render Texture` (created previously in the Textures folder) to the `Target Texture` field of the camera
47. Also remove the `Audio Listener` from the created Camera
48. The `Camera` should look at the `0,0,0` local position so that when a new object is created within the `Preview Slime Box` it is in the center of the `Render Texture`
49. In the `Project panel` open the `Materials` folder, right-click and navigate to `Create > Material` to create a new material
50. Rename the newly created material to a descriptive name, such as `Slime Preview Background`
51. Select the new material to view its properties in the `Inspector` panel in the Shader dropdown menu, select `Unlit > Color`
52. Set the color of the material to match the background color of your menu

![PreviewBox](https://github.com/Digital-Media/sco_2023/assets/45767457/4d49898f-59b1-4c91-9fb0-0735a50c19ce)

53. In the `Hierarchy` panel, locate and select the `-Managers-` GameObject
54. In the `Inspector` panel, click on the `Add Component` button
55. In the search bar that appears, type `CharacterManager` and create a new Script to add it to the `-Managers-` GameObject

```csharp
// CharacterManager.cs
using System.Collections.Generic;
using TMPro;
using UnityEngine;

public class CharacterManager : MonoBehaviour {
    public TMP_Dropdown characterSelectDropdown;

    public GameObject slimePreviewBox;
    public GameObject navMeshAgentParent;
    
    public List<GameObject> characterPrefabs = new();

    private GameObject agentMesh;
    private GameObject previewSlimeMesh;

    private void Start() {
        SetDropdownOptions();

        // Add listener for the Dropdown value changes
        characterSelectDropdown.onValueChanged.AddListener(delegate { DropdownValueChanged(); });

        // Set Current selection
        DropdownValueChanged();
    }

    private void DropdownValueChanged() {
        // Get the current index
        int index = characterSelectDropdown.value;

        // Destroy old Objects
        if (agentMesh)
            Destroy(agentMesh);

        if (previewSlimeMesh)
            Destroy(previewSlimeMesh);

        // Instantiate new Objects
        previewSlimeMesh = Instantiate(characterPrefabs[index], slimePreviewBox.transform);
        agentMesh = Instantiate(characterPrefabs[index], navMeshAgentParent.transform);

        // Set Position and disable shadows
        previewSlimeMesh.transform.localPosition = Vector3.zero;
        previewSlimeMesh.GetComponentInChildren<SkinnedMeshRenderer>().receiveShadows = false;

        // Set Position and scale
        agentMesh.transform.localPosition = Vector3.zero;
        agentMesh.transform.localScale = new Vector3(0.1f, 0.1f, 0.1f);
    }


    private void SetDropdownOptions() {
        // Clear current options
        characterSelectDropdown.ClearOptions();

        // Check if the list is not empty
        if (characterPrefabs != null && characterPrefabs.Count > 0) {
            // Create a list to hold the names
            List<string> options = new List<string>();

            // Loop through the GameObjects and add their names to the list
            foreach (GameObject gameObject in characterPrefabs) {
                options.Add(gameObject.name.Replace('_', ' '));
            }

            // Add the list of names as options
            characterSelectDropdown.AddOptions(options);
        }
    }
}
```

56. With the `Character Manager` component now added, you will see various fields in the `Inspector` panel
57. Assign all the necessary objects to the script and it should look like this in the end

![CharacterManager](https://github.com/Digital-Media/sco_2023/assets/45767457/da1ed6ea-4fef-4d44-b0fd-5d86f60550fb)

58. Save the scene by pressing `Ctrl + S` on your keyboard

![Menu2](https://github.com/Digital-Media/sco_2023/assets/45767457/0e5bc078-8f90-4d26-9894-133fc4c3101c)

## Deployment
1. Open the `Build Settings` window by selecting `File > Build Settings`
2. Click `Build` and select a `destination folder` for the apk file
3. Install the apk file to your Android device

## Final Results
Now you have a project which will automatically detect surfaces and create navigation meshes on them which can be used by any type of `NavMesh Agent`.

You can download the build demo on [itch.io](https://danielk0703.itch.io/ar-slime-demo).

### Screenshots

![Default Game View](https://github.com/Digital-Media/sco_2023/assets/3042690/9db889e8-ce43-4519-8862-728dd9055dc9)

![Character Selection View](https://github.com/Digital-Media/sco_2023/assets/3042690/db5f5250-9286-40a3-93e0-d0b499451c52)

![Game View with changed Character](https://github.com/Digital-Media/sco_2023/assets/3042690/5c0cad15-c191-4b62-95fa-df9d118ebb82)

## Next Steps
* In addition to the core mechanics you could add the possibility of throwing objects like food to the position where the slime should go and let the slime “consume” the object
* Introduce a hunger level and adjust the color of the slime depending on it
* Change the color of the tile where the slime is currently positioned
* Make use of the different animations already provided with the slime
* Add post processing to the scene to make it more pretty
* Add particle effects to the slime to make it more pretty
