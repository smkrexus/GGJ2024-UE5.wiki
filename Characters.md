# Setup
## Blender / 3D Program
Ensure model fits closely with UE default humanoid rig. We will work closely with humanoid rig as much as possible
* Use this workflow to import into blender / transfer weights https://youtu.be/PFaqjwpGxOc?si=5oiSxwp6WFloW4Rz
* Remove existing rig `Alt+P` then bind UE rig `Ctrl+P`
<br>![image](https://github.com/user-attachments/assets/4b7969c4-887a-49d7-91ba-4621f6bbeca8)

* Key Export settings - `Leaf nodes` disabled : `Primary Axis` X : `Secondary Axis` -Y
<br>![image](https://github.com/user-attachments/assets/6ae38f19-8e50-471a-8439-fe307ceb9423)

## Unreal
Import rig
Reassign to Humanoid Skeleton

Reassign or Update physics asset

Ensure all bones have physics constraints
* Add bodies with sphere / capsule
* Update physics constraints while holding `Alt`, this properly sets the constraint transforms
* Avoid using big numbers, the constraint should be generally small 15 - 30 degrees
* Avoid rotation on all axis

Ensure all new bones are placed in exclude list (BP Anim)

Update your BP Anim with skeleton if it has not already been done

Duplicate then Retarget your animations (assign skeleton)

Add pose data then link to new animations

Link pose data in `BP_Patient`

# Types
* Placeholder (orange dude)
* Female placeholder (new female)
