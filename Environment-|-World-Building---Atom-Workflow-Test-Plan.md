### Note: Document is a work in progress, and is in the process of being updated.

1.1 Preface Information  
 - Owners/Points of Contact  
 - Resources  
 - Applicable Components  

 1.2 Feature Workflow

 - Preparation & Prefabs  
 - Workflow Steps  

2. Physical Sky
3. Placing multiple Diffuse GI Probes and Reflection Probes in a level 
4. Deferred Fog
5. Multi-Layer Materials
6. Decals

### **Preface Information**

##### Owners/Points of Contact

List of applicable owners. 

|     |     |
| --- | --- |
| SDE | NAME |
| Primary QAE | Neil Widmaier |
| Secondary QAE | NAME |

##### Resources

Add any pertinent information here for documentation / Epics / Jira labels and filters here.

| Description | Link |
| --- | --- |
| Description | Link |
| --- | --- |
| \[Notable Document / Jira Filter / Etc.\] | \[Link goes here\] |
|     |     |

##### Applicable Components

1. Physical Sky  
2. Post Processing Volumes & Layers    
3. Multiple Reflection Probe
4. Multiple Diffuse GI Grids  
5. Deferred Fog
6. Multi-Layer Materials  
7. Decals

### 2 Feature Workflow

State the goal of the workflow here. What will be covered in the workflow | What does it test | How will it look in the end (You can post a screenshot of a completed workflow here as a guide)

##### 2.1 Preparation & Prefabs

List any necessary steps that must be done beforehand.

Include any prefabs that can be used to make putting together the workflow easier.

##### 2.2 Workflow Steps

Create a step-by-step guide for the workflow. The steps themselves should be simple, and the workflow should be comprehensive.

  

Physical Sky
------------

*   Create a new level
*   Select the Shaderball entity
*   Set the material component to "basic\_m10\_r-2" 
*   Add three new entities to the level, add a mesh asset to each (such as: "lucy\_high.fbx", "bunny.fbx", and "suzanne.fbx")
*   Add a different material to each, try to vary the reflective and roughness of the materials 
*   Place one object close to the shadershphere and on the same plane (about 1.5-2.5 meters), one at medium (about 3-4 meters), one further away (about 8-9 meters)
*   Delete the Global Sky element
*   Add a new entity to the level, give it a Physical Sky component
*   Level should look similar to this:

![Phys_sky](https://user-images.githubusercontent.com/79114701/195183482-db5fa88a-53e5-4d39-9f59-f13537690c2d.png)

*   Change the Sky Intensity slider and observe change in level

Sky Intensity 0.65

![Sky_intensity_065](https://user-images.githubusercontent.com/79114701/195183503-df69084f-5a45-4a8c-afcd-97acbc333500.png)

 Sky Intensity 4.5

![Sky_intensity_4 5](https://user-images.githubusercontent.com/79114701/195183518-17142b77-510c-4772-a0f1-e9a44cf0b1cf.png)

*   Change Sky back to Intensity to 4.0
*   Change the Sun Intensity slider and observe change in level

Sun Intensity 3.5

![Sun_intent_3 5](https://user-images.githubusercontent.com/79114701/195183547-f586eeb8-b3f6-42c2-9199-1ed0f0e64076.png)

Sun Intensity -4

![Sun_intent_neg_4](https://user-images.githubusercontent.com/79114701/195183555-0e65064a-edb5-4c67-93de-081c7809e7aa.png)

*   Change Sun Intensity back to 8
*   Adjust Turbidity value from 1-10, observe color change in sky
*   Set Turbidity back to 1
*   Adjust Sun Radius Factor from 0.1 - 2.0, observe change in sun
*   Change Sun Radius Factor back to 1.0
*   Enable Fog
*   Change Fog color, increase top height, and bottom height  
    Example of fog:  

![Phy_sky_fog](https://user-images.githubusercontent.com/79114701/195183618-a3a5f295-f6cc-4986-8f6a-7c43ede1df68.png)          

Steps to create a modular Physical Sky. (Had help from Jonny after asking why no light cam from the Physical Sky)

*   Create Entity
    
*   Zero out transforms
    
*   Add Physical Sky Component
    
*   Add Deferred Fog Component
    
*   Add PostFX Layer
    
*   Add the Sun under this Entity (Make the new Physical Sky Entity the parent)
    
*   Zero out the Sun Transforms
    

Now you will have a modular Physical Sky, see image:

![image2021-9-30_14-50-12](https://user-images.githubusercontent.com/79114701/195183793-279c75ac-9f96-4586-97f1-2e0d5fddfcb3.png)

Placing multiple Diffuse GI Probes and Reflection Probes in a level 
--------------------------------------------------------------------

*   Create a new level
*   Select the Shaderball entity
*   Set the material component to "basic\_m10\_r-2"
*   Copy 
*   Add six or more new entities to the level, add a mesh asset to each (such as: "lucy\_high.fbx", "bunny.fbx", and "suzanne.fbx")
*   Add a different material to each, try to vary the reflective and roughness of the materials
*   Move each around the origin on the XY plane, for 1-10 meters 

  

  

Deferred Fog
------------

*   Create a new level
*   Select the Shaderball entity
*   Set the material component to "basic\_m10\_r-2"
*   Add three to six new entities to the level, add a mesh asset to each (such as: "lucy\_high.fbx", "bunny.fbx", and "suzanne.fbx")
*   Add a different material to each, try to vary the reflective and roughness of the materials
*   Move each around the origin on the XY plane, for 1-10 meters 
*   Add a new Entity to the level named "Fog"
*   Add a "Deferred Fog" component to the entity and the required PostFX Layer
*   Change the Fog color, and adjust the Fog Start Distance to around 5 and Fog End Distance to around 15  
    Example:

![Fog1](https://user-images.githubusercontent.com/79114701/195183848-226c1565-2a7c-4a53-b01b-20ba3f7eb362.png)

*   Turn on "Enable Fog Layer" and "Enable Turbulence Layer"
* Change noise texture
*    Adjust each of the noise settings, observe the result

Example:

![Fog2](https://user-images.githubusercontent.com/79114701/195183866-6e15fcab-6898-4dac-be67-549c50641500.png)

*   Adjust the "Octave Blend Factor" observe the result

Example:

![Fog3](https://user-images.githubusercontent.com/79114701/195183894-e39fb510-a6ce-491a-84d8-b6014347292f.png)

Multi-Layer Materials
---------------------
In Blender, Maya or Max add Multi UVs Maps (Sets) to your mesh object.

![image2021-9-30_15-54-3](https://user-images.githubusercontent.com/79114701/195183931-c9f35f19-3a52-411a-985a-1ef68bcd16cc.png)

Export an .FBX

In o3de:

Drag the FBX into the scene.

Under the Entity, Add the Material Component.

Launch the o3de material O3DE Material Editor

Under File > New

![image2021-9-30_15-58-27](https://user-images.githubusercontent.com/79114701/195183956-d35ea557-b77a-439b-a55e-a34787bc52c6.png)

Select the Standard MultilayerPBR Material.

**After playing around with this Material Type, I think it has opportunities to be more intuitive, also has some broken areas I will report as bugs.**


  

  

  

Decals
------

*   Use AtomSampleViewer as the active project.
*   Launch Editor, create a new level
*   Add an entity, and assign a mesh component to it
*   Assign the cone.fbx to the mesh component, and give it a non-reflective material
*   Create two more entities, and add decal components to each
*   Assign the first decal to the material "airship\_symbol\_decal"
*   Assign the first decal to the material "airship\_nose\_number\_decal"
*   Move the first decal near the cone, and rotate until it project on the cone

Example:

![Decal1](https://user-images.githubusercontent.com/79114701/195183981-82a9bb42-1506-4074-bf47-16ddd38fa078.png)

*   Adjust Attenuation Angle observe change in icon (should become more opaque at lower values)
*   Adjust Opacity observe change in icon (should become more opaque/transparent up to the limit of Attenuation Angle)
*   Move the other decal so it projects on the cone, on top of the first decal
*   Set both decal's Attenuation Angle to 0.0
*   Adjust the Sort key of each decal, confirm that the decal with the lower key is obscured by the decal with the higher key

Example:

![Decal2](https://user-images.githubusercontent.com/79114701/195184008-ce8a541b-cd1d-49f4-8bfe-13c2b644bce3.png)
