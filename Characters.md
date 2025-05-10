# Setup
## Blender / 3D Program
Ensure model fits closely with UE default humanoid rig. We will work closely with humanoid rig as much as possible
* Use this [workflow](https://youtu.be/PFaqjwpGxOc?si=5oiSxwp6WFloW4Rz) to import into blender / transfer weights 
* Remove existing rig `Alt+P` then bind UE rig `Ctrl+P`
<br>![image](https://github.com/user-attachments/assets/4b7969c4-887a-49d7-91ba-4621f6bbeca8)

* Key Export settings - `Leaf nodes` disabled : `Primary Axis` X : `Secondary Axis` -Y
<br>![image](https://github.com/user-attachments/assets/6ae38f19-8e50-471a-8439-fe307ceb9423)

## Unreal
Import rig with .fbx export with `RECOMMENDED PRESET` for physics asset
* Using pre-made physics asset will have most of the required setup such as constraints, jiggle physics defined
* Refer to [Animation Simulation investigations](https://github.com/smkrexus/GGJ2024-UE5/issues/138#issuecomment-2864920738)
<br>![image](https://github.com/user-attachments/assets/8ced2b33-986f-4dc3-9a49-82206d7b6e1b)
![image](https://github.com/user-attachments/assets/dc462ab8-c78c-4e0a-b6cc-3c8036e60f4b)

### Physics Asset Setup
Ensure all bones have physics constraints, add if missing
* Update physics constraints while holding `Alt`, this properly sets the constraint transforms
* Ensure angular limits are properly defined and should be limited to maximum 2 axis
<br>![image](https://github.com/user-attachments/assets/720f72ab-01c1-4aab-91ff-d695d3143886)

### Animations Setup
Unique skeletons must create and reassign the following assets
`BPA_Patient_(Type)`:`BP_Patient`,
`BPA_Finisher_(Type)`:`BP_Camera_Target`
<br>![image](https://github.com/user-attachments/assets/5b288a59-0527-4bd8-9b34-01dd2faf762b)

Retarget your animations with `RetargetManager`
<br>![image](https://github.com/user-attachments/assets/e1410906-d57a-45b9-99bd-fabe82fe5992)
<br>![image](https://github.com/user-attachments/assets/eb50ec77-89cd-4b48-acbd-6916e010ce15)

Add pose data for animations and gameplay
<br>![image](https://github.com/user-attachments/assets/37c65231-ce4a-481e-a63d-70665927c557)

Setup proxy tables and animation choosers for finisher animations `PT_Finisher_Female` `CT_Finisher_Female`
Set your finisher tag in `DA_Finisher_Relief_Generic`
<br>![image](https://github.com/user-attachments/assets/6c22b144-aaa9-40b7-985e-68a5fa0417c1)

### Data Setup
Ensure all non-gameplay bones are placed in exclude list `PatientJointManager`
<br>![image](https://github.com/user-attachments/assets/86d60795-b347-4c14-9136-d376eac01ca0)

Link pose data `PatientPoseManager` & proxy table in `BP_Patient`
<br>![image](https://github.com/user-attachments/assets/6fc57d45-527d-4c02-95bb-f70126529927)

Set your new skeletal mesh in `BP_Patient`
<br>![image](https://github.com/user-attachments/assets/e8d82146-6daf-456a-96e4-68188a8c7c68)

# Types
* Placeholder (orange dude)
* Female placeholder (new female)
