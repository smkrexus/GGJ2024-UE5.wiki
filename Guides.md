Serves as a compilation of key information to setup data in Unreal
# Emotes
## Initial Setup
![image](https://github.com/user-attachments/assets/6280cc33-a213-42ff-86f4-76eab89f9449)
1. Create your tile map with emotes (128px). Ensure rows/columns are equal in number
2. Add it into \GGJ2024\AssetsRaw\UI\Emotes\Pack_[PackName]. Note the usage of AssetsRaw, do not place into game folder as it will trigger an import message
3. Use naming convention T_UI_Emote_[PackName]_Set_XX. 01 = Bad, 02 = Good, 03 = Excellent
4. Import your tilemaps into UE /Game/Assets/UI/Emote/[PackName]. 1 import per rating type

## Material Setup
1. Create a material instance from /Assets/Materials/UI/M_UI_TileMap if instances do not match number of tiles. MI_UI_TileMap_[GridCount]<br>
![image](https://github.com/user-attachments/assets/3ba470b1-298a-4473-9917-3dc66b6aca74)

2. Update grid values in instances<br>
![image](https://github.com/user-attachments/assets/f0a0f6de-5449-45ba-804e-a631a2093ee6)

## UI Widget Pack 
1. Create a new folder /Game/Blueprints/HUD/Emotes/Packs/[PackName]
2. Add new emote widgets extending from WBP_Emote_Base. Note: 1 widget per emote<br>
![image](https://github.com/user-attachments/assets/9143d1ff-66aa-4125-aa74-7cbed6aecc81)

3. Use naming convention WBP_Emote_Pack_[PackName]_[SetNumber]_[Index]<br>
![image](https://github.com/user-attachments/assets/3222edb2-083a-49f1-88d4-e1ba962edf07)

4. Create a new data asset pack<br>
![image](https://github.com/user-attachments/assets/8f1904c0-62ad-49f4-bd9a-a332cc97f1ba)

5. Add all your emote widgets into the emote array<br>
![image](https://github.com/user-attachments/assets/d93da85e-448a-4502-a007-7e0d8d668039)

6. Emote Pack can now be used in BP_MiniGame<br>
![image](https://github.com/user-attachments/assets/7e63a025-29d3-4a23-9780-7ec6a7de45ef)

## Reactions
Reactions are specific to the emote pack and can be used in a mix & match fashion with some restrictions
1. Create a new sub-folder in your emote folder /Game/Blueprints/HUD/Emotes/Packs/[PackName]/Reactions
2. Add new emote reaction widgets extending from WBP_EmoteReaction_Base Naming: WBP_EmoteReaction_[PackName]_[ID]-[Emotion]
3. Set your reaction image and size (128px)<br>
![image](https://github.com/user-attachments/assets/880f2a6b-36f0-4459-9584-42071ea84082)

## Emote Widget Setup
1. Set your desired tile map grid, texture and index for each of your widgets<br>
![image](https://github.com/user-attachments/assets/640df5a1-33c7-4d53-ac4e-c3c31eb096eb)

2. Define the collection this emote is linked to. Example shows the tag used for ratings<br>
![image](https://github.com/user-attachments/assets/3d84ece7-1320-4876-baae-d02cc793c2c6)

3. Define the layout of your emote. Default should be using centralised layout<br>
![image](https://github.com/user-attachments/assets/be7c206a-f252-45ab-a41e-46ba13ce7056)

4. Customise your background<br>
![image](https://github.com/user-attachments/assets/20049dce-493a-4d99-85b3-feae123895b1)

5. Customise reactions. These are additional overlay widgets mix & match format. DebugDisplayEnabled for example<br>
![image](https://github.com/user-attachments/assets/b4bf7717-f1b7-4bc9-9adb-f6eda70ac979)

6. Customise effects. These can be set for overlay or face only <br>
![image](https://github.com/user-attachments/assets/6d90a3a4-6e95-4ccd-b383-f759766ae89c)

# Mini Games
## Finishers

# Patient Poses
## Level Sequence Setup
1. Open /Content/Skeletal/L_Gym_PatientSequences.umap
2. Create a new level sequence in Sequences sub-folder
3. Drag into scene, click open Level Sequencer. This will open up the sequencer window
<br>![image](https://github.com/user-attachments/assets/2dcfa911-fa3a-4bce-a3d5-b9b3cd4716a9)

4. Add the intended character into sequencer. Eg. Tutorial_TPP
<br>![image](https://github.com/user-attachments/assets/5281a229-c37c-44c4-bef4-e6a80951009c)

5. Add the control rig intended to pose the character
<br>![image](https://github.com/user-attachments/assets/9c75fc13-2482-4a61-a2fa-f0c3ad5ffa3d)

6. You must be in Animation Mode in order to view & pose the control rig. Remember to save your sequence regularly
<br>![image](https://github.com/user-attachments/assets/b2a88f39-0df8-4427-ab60-97476f344b35)

## Export your sequence
1. Once you are done posing, right click "Tutorial_TPP" or your character in the sequencer. Select Bake Animation Sequence
<br>![image](https://github.com/user-attachments/assets/cdc13f78-196f-415a-83b6-9ef2b5daf6bd)

2. Select save path and name your animation sequence. Naming convention AS_Patient_[Animation]_[Counter]. Click export and save your animation
<br>![image](https://github.com/user-attachments/assets/44a21664-3882-46af-a227-0f036b3b4284)

## Add into pose list
1. Navigate to BP_Patient -> PatientPoseManager component -> PoseData. Choose to update existing or use new pose data
<br>![image](https://github.com/user-attachments/assets/6de87361-a151-4e88-8e3a-487d5d498347)

2. Add a new entry to the data table. Add the related data for animation and set the ID to 1 more than previous
<br>![image](https://github.com/user-attachments/assets/ad069560-4ccf-4d16-8463-1060b82f9134)
<br>![image](https://github.com/user-attachments/assets/9d1befe6-c492-434c-8176-81b4a6111ca8)

3. You should now see the context menu filled with your new pose. Clicking the button will change the patient's pose to the newly added pose
<br>![image](https://github.com/user-attachments/assets/dac69175-ca5d-4c6a-a976-44f9b944dadf)
<br>![image](https://github.com/user-attachments/assets/d1c3f55d-23ac-4618-9970-e2a0ec981a81)