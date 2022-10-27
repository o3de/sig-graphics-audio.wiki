Step 1: Model in DCC
====================

Make a model using your preferred DCC (maya, 3ds max, blender) with the following parts:

*   **Cloth mesh**
    *   This is the cloth mesh that is going to be rendered and simulated.  
![env_ModelDCC1](https://user-images.githubusercontent.com/79114701/198370411-0b165dc8-3e8a-4cb6-a642-b92c1687d1b7.png)

    *   (Optional) The vertices can have color, using DCC vertex painting tool assign values to the** red channel**:
        
        *   **0 means the vertex won't be affected by cloth simulation**, it will be static.
        *   **Any other value represent the invert mass** of the vertex. For example a value of 0.3 in the red channel means the vertex has a mass value of 3.33 (from 1.0/0.3). The smaller (darker) the value the greater the mass.
        
![env_ModelDCC2](https://user-images.githubusercontent.com/79114701/198370466-13b9b60a-8f98-4ce0-85f3-8053ebda779f.png)
*   (Optional) Any other static mesh not related to cloth.
    *   Any other static meshes to be rendered with the cloth.

Export this file to LY using fbx.

Step 2: Import into LY
======================

*   In LY editor, find the fbx file in Asset Browser
*   Right click, Edit Settings  
![env_Import1](https://user-images.githubusercontent.com/79114701/198370509-7a50e4a0-982a-47fe-8e74-0afea4d06850.png)
*   Setup the mesh in the **Mesh tab**
    *   Give the mesh a name
    *   Make sure the cloth mesh has been selected in "Select Meshes"
    *   (Optional) Select also any other static meshes if desired.  
        ![NewEnvFB1](https://user-images.githubusercontent.com/79114701/198370541-63c9b68b-c862-41d4-b699-c0360f65f020.png)

    *   **Add a Cloth Modifier**
        
        *   Select the **the cloth mesh** from the drop-down list**.**
        *   Select the **vertex color stream that includes the invert masses.**
            *   If no vertex color stream is provided it will default the invert mass to 1.0 for all the vertices.
        
        
![NewEnvFB2](https://user-images.githubusercontent.com/79114701/198370587-f9197c86-2065-464e-908f-7571ccc12c09.png)

*   Click the Update button

Step 3: Entity setup in LY
==========================

*   In LY editor, **add a new entity** to the world
    
    *   Add a **Mesh Component** and reference the mesh asset and material.
    *   Add a **Cloth component**
        *   Select one cloth mesh. The drop-down lists all the cloths inside the Mesh.
        *   Tweak cloth settings to control the motion of the cloth
    
![NewEnvFB3](https://user-images.githubusercontent.com/79114701/198370636-ad7552f0-a497-47f2-a9b9-471523619bea.png)
![NewEnvClothComp](https://user-images.githubusercontent.com/79114701/198370650-09b65f71-2f4d-4a2e-8b7e-5c7bacb5f252.png)


Step 4: Testing
===============

In LY editor, enter play mode (Ctrl+G)

To enable debug visualisation of cloth, bring up console terminal and enter the command 'cloth\_DebugDraw' with the level of debugging desired:

*   0: No cloth debug visualisation
*   1: Draw wireframe cloth mesh and particles, coloured by the inverse mass values.
*   2: In addition, draw the character cloth colliders.


Step 1: Character model in DCC
==============================

Make a character model using your preferred DCC (maya, 3ds max, blender) with the following parts:

*   **Body mesh (not related to cloth)**
    *   Visual representation of the character, skinned to the skeleton, doesn't include cloth.  
        ![char_ModelDCC1](https://user-images.githubusercontent.com/79114701/198370687-ab800879-8961-43bb-aace-b72f52cfe5be.png)

*   **Cloth mesh**
    *   This is the cloth mesh that is going to be rendered and simulated.  
![char_ModelDCC2](https://user-images.githubusercontent.com/79114701/198370790-78ebbd42-72ad-4b81-87a2-32a25b70f7be.png)
![char_ModelDCC3](https://user-images.githubusercontent.com/79114701/198370798-b969bae1-cbbc-47d6-8aef-6ac253c72403.png)
    *   It has to be skinned. The bones don't have to be exclusive for the cloth mesh. Since the cloth simulation is going to take over, it's recommended that the number of additional bones added just for cloth to be low.
    *   The vertices can have color, using DCC vertex painting tool assign values to the** red channel**:
        
        *   **0 means the vertex won't be affected by cloth simulation**, it will follow its bone's animation (anchor).
        *   **Any other value represent the invert mass** of the vertex. For example a value of 0.3 in the red channel means the vertex has a mass value of 3.33 (from 1.0/0.3). The smaller (darker) the value the greater the mass.
        
        
![char_ModelDCC4](https://user-images.githubusercontent.com/79114701/198370836-52ef32fa-ceff-47eb-a004-09b51a08aee7.png)
*   **Skeleton**
    *   Normal ordinary bones for the character and cloth.
    *   (Optional) Cloth mesh can have its own bones to drive it, or use any bones of the skeleton.
*   **Animations**
    *   Feel free to animate the entire skeleton, including cloth bones.
    *   Hand-authored cloth animations can blend with simulated cloth animations at runtime.

Export this file to LY using fbx.

Step 2: Import Character and Cloth into LY
==========================================

*   In LY editor, find the fbx file in Asset Browser
*   Right click, Edit Settings  
    ![char_import1](https://user-images.githubusercontent.com/79114701/198371169-addaf022-9d34-4453-afbe-618d0a09bc91.png)

*   Setup the actor in the **Actor tab**
    
    *   Give the actor a name
    *   Make sure all character meshes are selected, included cloth mesh, in "Select base meshes".  
        ![char_import2](https://user-images.githubusercontent.com/79114701/198371217-709a44b1-2917-4e11-9fc7-e1b52ce5826b.png)

    
    *   **Add a Cloth Modifier**
        
        *   Select the **the cloth mesh** from the drop-down list**.**
        *   Select the **vertex color stream that includes the invert masses.**
        ![NewCharFB1](https://user-images.githubusercontent.com/79114701/198371264-7a1c2589-0ad7-40bd-89e4-f6a20d00092e.png)

        
*   Press Update button

Step 3: Entity setup in LY
==========================

*   In LY editor, **add a new entity** to the world  
    *   Add an **Actor component** and reference the actor asset and material.
    *   Add an **Anim Graph component** and reference the actor anim graph asset and motion set.
    *   Add a **Cloth component**
        
        *   Select one cloth mesh. The drop-down lists all the cloths inside the Actor.
        *   Tweak cloth settings to control the motion of the cloth
        *   NOTE: When using Cloth component with Actors it shows the parameter '**Animation Blending**' to blend between cloth simulation and skinning animation.
        
          
![NewCharFB3](https://user-images.githubusercontent.com/79114701/198371326-bc8d7bc8-2a07-4f8a-92ec-2abfcfb5dd5d.png)
![NewCharClothComp](https://user-images.githubusercontent.com/79114701/198371338-d423f719-8cda-4871-994d-2a64cb4f7513.png)


Step 4: Setup Cloth Colliders in LY Animation Editor
====================================================

*   In LY editor, open Animation Editor with the character's actor asset.  
    ![char_collision1](https://user-images.githubusercontent.com/79114701/198371379-6174c850-c665-48cb-8b15-19f26c4111d1.png)
*   Switch to Physics layout  
    ![AnimEditorLayouts](https://user-images.githubusercontent.com/79114701/198371428-72817e4d-55a8-4a8f-92b9-d9427e364a30.png)
*   Select the bone of the skeleton you wish to add a cloth collider to.
*   Right click on the bone to open cloth menu. You can add colliders (capsules or spheres) or you can copy them from Hit Detection, Ragdolls or Simulated Objects.  
![AnimEditorSkelCloth1](https://user-images.githubusercontent.com/79114701/198371467-2a0959ac-065f-454a-a46d-8cb56bb003f0.png)
![AnimEditorSkelCloth2](https://user-images.githubusercontent.com/79114701/198371486-f30267b8-2f42-4aa0-87bc-dd7ad67e6379.png)
*   The Cloth Colliders tab will show the list of cloth colliders for the selected bone.
*   Adjust the dimensions, offset and rotation of cloth colliders.  
    ![NewCharFB4](https://user-images.githubusercontent.com/79114701/198371514-2981b406-a19c-4910-b060-5b34012e7855.png)


Step 5: Testing
===============

In LY editor, enter play mode (Ctrl+G)

To enable debug visualisation of cloth, bring up console terminal and enter the command 'cloth\_DebugDraw' with the level of debugging desired:

*   0: No cloth debug visualisation
*   1: Draw wireframe cloth mesh and particles, coloured by the inverse mass values.
*   2: In addition, draw the character cloth colliders.
