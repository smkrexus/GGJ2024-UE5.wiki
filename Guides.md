Serves as a compilation of key information to setup data in Unreal
# Interaction
## Component & Collision Setup
Update collision settings on `Meshes` or `Collision`  components with `Custom_InteractionArea` collision preset
<br>![image](https://github.com/user-attachments/assets/685ccd42-a050-4117-b06a-2305f2e42c12)

Add unique component tag `Interact.[Description]`
<br>![image](https://github.com/user-attachments/assets/b74c3ce5-c7e8-4383-981f-681b3325e9d8)

## Blueprint Setup
Add `InteractAreaComponent` to your actor. Call `InteractAreaComponent::AssignArea` to link collision
- Listen for Interact Events `OnInteracted` `OnDetected` as needed
<br>![image](https://github.com/user-attachments/assets/a7781660-8464-47a0-bea1-be8c4daf3219)
<br>![image](https://github.com/user-attachments/assets/96d17ac5-50ee-4b08-9bd8-4751c6e5dd9a)

## Data Setup
Create data asset from `InteractableInfoData` to reference in `InteractAreaComponent`
<br>![image](https://github.com/user-attachments/assets/2e02c44e-38fc-4a28-929a-cd7df8cdbfbd)

Fill in your interaction info
<br>![image](https://github.com/user-attachments/assets/9af35f5e-9d24-4a5e-8176-c8417fca375a)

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
2. Add new emote reaction widgets extending from `WBP_EmoteReaction_Base` Naming: WBP_EmoteReaction_[PackName]_[ID]-[Emotion]
![image](https://github.com/user-attachments/assets/435ae86c-6b00-4381-9d92-09e1650267db)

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

> [!CAUTION]
> **Missing step on how to rotate AND translate face**
> ![image](https://github.com/user-attachments/assets/0c421a13-594b-4e58-b5c3-9b06087c5e13)


# Finishers
## Creating a Finisher Set
1. Add a new sub-folder in /Game/Assets/VFX/Finisher/Sets/[SetName]
2. Create a new level sequence for your finisher. Naming LS_Finisher_[Type]_[Index]

## Level Sequence Setup
1. Open /Content/Skeletal/L_Gym_PatientSequences.umap
2. Drag into scene at origin for cleaner positional reference, click open level Sequencer
<br>![image](https://github.com/user-attachments/assets/33246d03-5c3e-42d6-a5ec-68074e6c7030)

3. Add your character into sequencer depending on finisher type<br>
Fixed Origin: BP_Camera_Target_Example (simple - Convert to Spawnable)
World Space: BP_Patient (advanced - Binding Required)
<br>![image](https://github.com/user-attachments/assets/2b76e2a7-e4d1-47b0-bf5b-8c2b4a5946b5)

4. Set an animation for the character
<br>![image](https://github.com/user-attachments/assets/cc8bb6a5-1cb5-496e-947a-b3009cb8cb55)

If using BP_Patient or any actor with Animation Blueprint, you need to add this track below to view in editor. Remove this when you're done
<br>![image](https://github.com/user-attachments/assets/6b92cc1b-d4bb-4cb9-bc73-3e041ebf07e2)

5. Create a camera cut & update the standard camera settings if desired
<br>![image](https://github.com/user-attachments/assets/3841b31f-5ce6-4a33-aac0-6280b5fa3c55)
<br>![image](https://github.com/user-attachments/assets/40f7bf0d-0878-4077-a271-f164bc10e0cf)

6. Create your camera animation by adding animation keys. Try to keep within 60 frames. Preview using the camera cut viewport lock button
<br>![image](https://github.com/user-attachments/assets/8f4b7100-122c-4caa-9527-604afbe5e31c)
<br>![image](https://github.com/user-attachments/assets/bffc06b2-5089-4ea9-80e9-e1585eacd908)

## Post Process Background
_For Fixed Origin_
1. Create a post process volume in scene
<br>![image](https://github.com/user-attachments/assets/5e4237d1-ea74-4fb2-a431-dffddb797e82)

2. Set required settings. Unbounded + Post Process Material from /Game/Assets/VFX/PostProcess
<br>![image](https://github.com/user-attachments/assets/4e6a36fb-5280-4387-84f5-0e8a87ef3632)
<br>![image](https://github.com/user-attachments/assets/ce72d564-ef7d-4d09-9d18-32e87ec38dff)

3. Open your level sequence. Add the post process volume and convert to spawnable
<br>![image](https://github.com/user-attachments/assets/418ac30d-7abc-413c-93c2-3bc232c67a03)

## Scripting Setup
_For World Space_
1. Add tag binding "Target" to BP_Patient
<br>![image](https://github.com/user-attachments/assets/3d1c355b-a608-4817-8f28-8f2ebff748aa)
<br>![image](https://github.com/user-attachments/assets/14a161f8-9e4d-48dc-9432-21a8e8f4984b)

2. Add 2 event triggers from BP_Patient at start and end. Bind both to SetRenderCustom (Enabled / Disabled) respectively)
<br>![image](https://github.com/user-attachments/assets/eb633caf-ef02-41ac-870f-f4a6d84d75a1)
<br>![image](https://github.com/user-attachments/assets/35447f97-ab59-40c9-b85e-08ad800bcc54)

3. Add 2 event triggers on skeletal mesh. Bind to set animation mode (Asset / Blueprint) respectively
<br>![image](https://github.com/user-attachments/assets/89d95b06-6111-40be-ac2a-aef9c0bd8993)
<br>![image](https://github.com/user-attachments/assets/05ddb0cf-7c69-4386-92e7-f1292d169400)

## Add to FinisherSetData
1. Open exisitng data asset or create new data asset from PDA_FinisherSetData
<br>![image](https://github.com/user-attachments/assets/23a1eaee-eca6-4db1-931e-d7111cc249b4)

2. Add your entry and define your finisher effect and related transition. Use transitions from /Game/Assets/VFX/UI
<br>![image](https://github.com/user-attachments/assets/28c1072f-847d-4359-ba75-05e3690a3eb4)

3. Add your data asset (if new finisher set) to BP_MiniGame FinisherHandlerComponent. CollectionTags = Rating to display finisher
<br>![image](https://github.com/user-attachments/assets/546fdf14-0ff0-4560-afa4-e6a3cdbd1680)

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

# UI
## Popup
1. Create a new actor extending from `BP_Popup_Base`
2. Create widget implementing `BPI_Widget_ViewModel` and an input class extending from `B_InputController_Popup_Base`. Fill Widget/Input classes on `BP_Popup_Custom` you just created.
<br>![image](https://github.com/user-attachments/assets/a414363f-7ff2-4bbe-8280-49f2e804f980)
<br>![image](https://github.com/user-attachments/assets/31194d11-9a6f-42a1-b8e2-b6dfcacc29ff)

3. (Optional) Select an `InputMappingContext` to customise your inputs, else it defaults to `F` / `ESC` to close popup
<br>![image](https://github.com/user-attachments/assets/dea9dd87-b3d1-469c-a32b-0cadf2482969)

4. Retrieve `B_PopupManager` from PlayerState then call `CreatePopup` which requires a ViewModel `B_VM_BaseComponent`
<br>![image](https://github.com/user-attachments/assets/c7075a67-1d3d-4e19-a4c4-c80f5d05a657)

### Patient Review
Each word bank in `/Game/Blueprints/Patient/Session/5_Summary` corresponds to a review rating
<br>![image](https://github.com/user-attachments/assets/ea494d4a-f707-4539-8335-13c341c0cae1)

Populate the text fields accordingly to be displayed on the `Review Form` after each patient session
<br>![image](https://github.com/user-attachments/assets/60deddc1-b684-424a-a76a-bda9241ffe68)
<br>![image](https://github.com/user-attachments/assets/274e61e2-cb9c-414f-a86c-c74cd5731d02)

## Buttons
1. Create widget extending from `WBP_Button_Base` which has basic controls readily available
- `WBP_Button_LoadLevel` for changing scenes or quitting game
- `WBP_Button_URL` to load a URL on click
<br>![image](https://github.com/user-attachments/assets/1176f52e-d9c7-45c7-923a-8b715a41b21a)

2. Bind `AssignClickDelegate` if using `WBP_Button_Base`
<br>![image](https://github.com/user-attachments/assets/7ce757fb-72cc-4612-935a-11a0675bcdb3)

## Notification
1. Create a `Channel` from `B_Notification_Channel_Base` & view model from `B_VM_Notification_Channel`
- Add related info into Notification Channel
- `Extension Slot` refers to the slot name in `WBP_Player_MasterUI` through `GetExtensionSlot`
<br>![image](https://github.com/user-attachments/assets/c8adc82e-a221-46c0-bab3-3b05519e7fba)

2. Create `Message` from `B_NotificationChannelMessage_Base` and widget `WBP_NotificationDynamicMessage`
- Link them up in `NotificationChannelMessage` object
- Design your message layout and override `GetUI_Title` `GetUI_Message` or their RichText versions `GetRichUI`
<br>![image](https://github.com/user-attachments/assets/5c7b8e20-47a6-41ac-b5c5-d029e434830f)

3. Create widget extending from `WBP_NotificationChannel_Base` for layout and `WBP_NotificationChannelMessage_Dynamic`
- Design your layout with `ListView` and return it in `GetList`
- Assign `EntryWidgetClass` with `WBP_NotificationChannelMessage_Dynamic`
<br>![image](https://github.com/user-attachments/assets/b48910f8-0b1e-4eae-9c74-95cdb311b3bc)
<br>![image](https://github.com/user-attachments/assets/0ce6e434-6e76-4b77-8664-72905890cb1f)

4. Add functionality by overriding `RegisterMessageSlotObject` and `RegisterMessageObject` and cast to message classes
<br>![image](https://github.com/user-attachments/assets/8c5bedfb-d5e0-4314-9917-445e7df9a5a0)

5. Add your newly created `Channel` into `GS_GameStateCustom` `NotificationChannelManager`
<br>![image](https://github.com/user-attachments/assets/664fe58b-15ed-4ae6-bb11-a5d8a98e294f)

6. Display your message by calling `NotificationChannelManager::AddMessageToChannel` and selecting the intended channel and message display
<br>![image](https://github.com/user-attachments/assets/3626e98b-40cf-4928-b2bc-c843b9796d56)

# Inputs
1. Create and setup an InputMappingContext and InputAction as needed
<br>![image](https://github.com/user-attachments/assets/368d6feb-4812-4c4a-a1ed-690b0bdf7820)

2. Create an input class extending from `B_InputController_Base` and set your `InputMappingContext` into `InputMaps`
<br>![image](https://github.com/user-attachments/assets/bad61bcf-82bc-4ec6-9641-9612efcfcf86)

3. Call `AddInputController` and select the controller, class and target the inputs should be fed to
<br>![image](https://github.com/user-attachments/assets/d351c231-4d16-4337-8b66-15eb1fcbb86a)

4. Override `RegisterTargetForInput` on your `B_InputController_CustomClass`. This comes from the parameter in `AddInputController`
<br>![image](https://github.com/user-attachments/assets/a59f387a-7bb9-4d27-9c6a-9e1d4913d2c9)

5. Link your `InputAction` event. This must match the the `InputAction` used in `InputMappingContext`
<br>![image](https://github.com/user-attachments/assets/27fdc818-1de6-4b52-9e9e-6fad739ce5b7)

# Scoring & Rewards
## Scores
1. Create a UObject extending from `B_SessionScore_Base` and customise your score details
- `Descriptor`: Tag used to retrieve score info (Optional)
- Override `GetScoreName`(FText& OutText) and `GetScoreFormat`(FText& OutScoreFormat, FText& OutRewardFormat) as needed
<br>![image](https://github.com/user-attachments/assets/241f2f2d-7ecb-4225-976d-b8dc8cc262e3)

2. Use `CreateScore` macro. Ensure your component/actor implements `BPI_SessionScore_Interface`
- `GetScores` interface implementation should return all scores created from `CreateScore`
<br>![image](https://github.com/user-attachments/assets/d6a798b9-9168-4cc1-89ce-31bb75c6273e)
![image](https://github.com/user-attachments/assets/f96f4f09-561a-419c-a783-2fa111781910)

3. Call `CompileScores` then `DistributeMethod` to give rewards to the player. See example from `B_Objective_Patient`
<br>![image](https://github.com/user-attachments/assets/228794da-d99c-4482-b504-dc3e6dc62812)
![image](https://github.com/user-attachments/assets/07ccf1fe-d9eb-4ed4-a28c-d1e913e432fd)

## Reward Items
Create a new reward item using a `DataAsset` extending from `PDA_RewardItem`
- `Display Image`: Image used in reward cards
- `Display Name`: Text used in rewards
- `Decorator Name`: RichText row name used in `DT_RichImage_Rewards`
- `Distribution Class`: How this reward item is given to the player `B_RewardDistributionMethod_Base`
<br>![image](https://github.com/user-attachments/assets/29290eb2-4fdd-4c3c-bc80-f02066325884)
<br>![image](https://github.com/user-attachments/assets/45b83108-9096-435c-b986-09ee90aae3a9)

# Scenario
## Defining Scenarios and objectives
`DT_ScenarioDefinition` each row relates to a scenario, selectable in the main menu
- `Definition` defines the mission name and days
- `World` defines the level used for this scenario
- `Missions` defines objectives for this scenario, passing each objective awards the player with 1 `Influence Point`
<br> ![image](https://github.com/user-attachments/assets/5713479e-d050-4bc3-a538-cbc0399ee1d0)

## Objective Observer Pattern
Track objectives by subscribing to related `Observables`
- `ObjectiveConditions` will implement `BPI_Observer` interface
- Objects can implement `BPI_Observable` interface if it can be observed
- Limited to 1 observer / observable interface

Example:<br>
`B_ObjectiveCondition_Counter_Subscriber` implements `BPI_Observer_Objective_Counter`
<br>![image](https://github.com/user-attachments/assets/d00a8217-ae7e-4cb1-9480-0be72f075246)

`B_ScenarioScore_Subscriber` implements `BPI_Observable_Objective_Counter`
<br>![image](https://github.com/user-attachments/assets/f254d4fd-d600-4541-9b97-f922678a1b28)

### Create Observer/Observable Pair
Duplicate items in subfolders within `/Game/Blueprints/Core/Objective/Interface`
<br>![image](https://github.com/user-attachments/assets/7dd1dd7e-fc92-4ff1-ac38-d825383cb752)
![image](https://github.com/user-attachments/assets/804d7ce9-ca4e-4d45-915e-d8fd4fab7c00)

`BPI_Observer<Type>` contains an Update function
- Parameters are customised PER OBSERVER (or use structs if desired)
<br>![image](https://github.com/user-attachments/assets/427d2f9d-07f0-4cdc-8f98-51ef489dc5d8)

`BPI_Observable<Type>` contains Subscribe and Unsubscribe functions
- Update parameters to match associated types
- Unsubscribers are returned when subscribing to allow `BPI_Observers` to unsubscribe through Dispose()
<br>![image](https://github.com/user-attachments/assets/910b1aaf-072a-4e2c-92d2-37bf72779792)

`B_ObjectiveUnsubscriber<TYPE>` implements `BPI_Disposable`
- Update all parameters to match `BPI_Observer/Observable` types, including `Unsubcribe` call for Observable
<br>![image](https://github.com/user-attachments/assets/872147f4-1cf8-4075-8157-a678e5cca4a5)

Validate interface implementation with `DA_ObjectivePairInterface_<TYPE>`
- Attach to `B_ObjectiveCondition` NotifyInterface field to define intended subscription usage
<br>![image](https://github.com/user-attachments/assets/b477d72c-7001-42e0-a9cf-b970b93c324b)
<br>![image](https://github.com/user-attachments/assets/8717b648-af4e-44bc-8b25-bee719b4a963)

### Sending Updates `OBSERVABLE`
Implement `Subscribe`
- Construct Unsubsriber related to observer/observable pair
- Cache `Observers` to send updates
<br>![image](https://github.com/user-attachments/assets/d915d1a3-3cff-4fe3-aa8f-b49fde0bfed7)

Implement `Unsubscribe`
<br>![image](https://github.com/user-attachments/assets/211d40bd-44d3-4055-9a5d-cc50bdd56339)

Call `Update` for all cached `Observers` when ready to send updates
<br>![image](https://github.com/user-attachments/assets/ee6963ff-8924-4e17-9579-1cced40a4471)

### Retrieving Updates `OBSERVERS`
Override `FindHandler` in `B_ObjectiveCondition`
- Object parameter in `FindHandler` is `GameState`
- Search for your `Observable` then call `ValidateSubscription`
Example: Search for `SubscriberScore` through `GameScenarioCounter` and subscribe to it
<br>![image](https://github.com/user-attachments/assets/0340937c-08a4-446f-80ee-9fc25cdd2027)

Implement `Update` through `BPI_Observer`
- `OnConditionUpdated` is dispatched for any listening UI element
- Call `Completed` when your target is reached
<br>![image](https://github.com/user-attachments/assets/58a418ed-67d8-4173-99db-a8d34bf1ae66)

# Prompt
`/Game/Blueprints/Core/Notification/Prompt`
## Prompt Target
Attach `B_PromptTarget` to your actor and fill settings for Input and ViewModel
<br>![image](https://github.com/user-attachments/assets/8e919d00-4a3b-4b12-abab-25ffef6ba2ce)

## Prompt Input Shortcut
Add and Implement `BPI_InputShortcutAction` onto your actor
- Create child extending from `B_InputController_Prompt_Base` and override `InputMaps` accordingly
<br>![image](https://github.com/user-attachments/assets/9de730a3-4b65-4d56-ab99-02a0c9321472)
<br>![image](https://github.com/user-attachments/assets/6e36123c-51bb-4281-8b68-3134d93aa984)

## Prompt View Model
Set default widget you intend to display in `B_VM_PromptHandler`
- Ensure your `SlotName` matches an existing slot on `WBP_Player_MasterUI`
- Extend your widget from `WBP_Prompt_Base` and override `GetAnimation` / `GetRichUI functions`
<br>![image](https://github.com/user-attachments/assets/3196bae5-790c-4eaf-ad1b-f7de720de1be)
<br>![image](https://github.com/user-attachments/assets/c68af1a5-e5cf-408a-82e9-5886074e0471)

# Stat Modifiers
Ensure `StandardModifiers` plugin is enabled and imported into project
<br>![image](https://github.com/user-attachments/assets/8d39cb53-4e3f-4360-9bcb-feecda2ac20d)

Define which `B_Stat` to be modified and `GameplayTags` apply conditions and outcomes
- Create a new `DataAsset` from `PDA_StandardModifier`
<br>![image](https://github.com/user-attachments/assets/effe426c-9df6-4966-8f3a-78dab3d90b71)
<br>![image](https://github.com/user-attachments/assets/2423a4ad-8629-411d-9f68-3e5e6cba03d4)

## Applying Modifiers
Ensure variables are constructed using `B_Stat` to interface with modifiers
<br>![image](https://github.com/user-attachments/assets/2d284bb8-75e4-4f86-a6e0-36f24bdbc876)

Validate modifiers using `ShouldModifyValue` then call `ModifyValue`. Example uses `Event` severity for its index
- Push your values into `B_Stat` using `Change` if needed
<br>![image](https://github.com/user-attachments/assets/0baba247-9142-4a5e-8090-62f3c3672402)
<br>![image](https://github.com/user-attachments/assets/05028403-673a-43f3-910d-4f11e9743e96)
![image](https://github.com/user-attachments/assets/b4ab1e2c-e8ce-4543-899c-5542f2d5c2e1)

# Mini Games
## Standard Games `MiniGame_Base`
Add `MiniGameStarter` and call `StartWithJoint`. Game selected is defined by `DT_MiniGame_PatientMap`
<br>![image](https://github.com/user-attachments/assets/6795fc44-2557-4213-a805-15280c6fa27d)

Assign Game based on joint name in `DT_MiniGame_PatientMap`
<br>![image](https://github.com/user-attachments/assets/09e7890e-dc47-43e1-80b0-a744d1a6c9bc)

Customise controls, widgets and additional feedback eg. [Emotes](https://github.com/smkrexus/GGJ2024-UE5/wiki/Guides/_edit#ui-widget-pack), `Finishers` in `FinisherHandlerComponent`
<br>![image](https://github.com/user-attachments/assets/36faf13e-6110-4c69-be10-16d2e8548dfa)

## Simple Games `MiniGameSimple_Base`
Add `MiniGameSimpleStarter` and call `CreateGame`. Game selected is defined by index
<br>![image](https://github.com/user-attachments/assets/05bd378d-51b2-47a8-9674-3531f98e3ca1)

Set your `InputController` and `ViewModel` for controls and screen widgets
<br>![image](https://github.com/user-attachments/assets/ddac5c36-7205-420c-b8cd-260d7631c979)

# Gameplay Effects
Construct a `GameplayAction` from `GameplayEffectSpecAction`
- Override `OnActivateAction` and call `ApplyEffects` to apply effects onto  `Subject`
- Define gameplay effects which are applied based on an `AttributeTag` with possible feedback
<br>![image](https://github.com/user-attachments/assets/4e580b4c-2821-4d6b-ae02-e18882284e71)
![image](https://github.com/user-attachments/assets/11e685c4-585f-4500-88dc-c2801a933595)

> [!NOTE]  
> Remember to call `EndAction` on `GameplayEffect` when it should no longer be applied
> <br>![image](https://github.com/user-attachments/assets/cf351ef6-89ab-478a-a3c7-4100b836b8f4)

Create `GameplayAttributeComponent` and add your attributes. Each attribute contains a `GameplayTag` and `Value`
<br>![image](https://github.com/user-attachments/assets/ced2b807-da6d-4551-b24a-92df3d2bb0b9)

Override `PreAttributeModified` and define modifications for each `Attribute`. Use `AttributeModified` to set its value
<br>![image](https://github.com/user-attachments/assets/1099872b-47ef-479a-92ab-fb97b2ea3f4b)
<br>![image](https://github.com/user-attachments/assets/f291a960-a286-464b-a894-3c7e5401755b)

Create `GameplayEffectFeedbackWrapper` to contain the feedbacks per GameplayEffect applied
- Select or create `GameplayEffectFeedbackEmitter` & override `GetSpawnLocation` for a particle effect
<br>![image](https://github.com/user-attachments/assets/6262b926-4432-49a8-b8ad-bb9b24747881)
<br>![image](https://github.com/user-attachments/assets/b54c6f0a-96c5-4126-8dba-d16c5ab9388f)

> [!TIP]
> Define your `AttributeEvents` and bind to them to determine what happens when attributes are updated
> <br>![image](https://github.com/user-attachments/assets/0eef9c9e-7c27-431b-91f4-ea71cb7b3aa2)

# Game Events
Create a `GameEvent` extending from `ScenarioEvent_Base` and set a unique `EventTag`
- Override `Initialize` function
- Use `OnEventBegin` / `OnEventClear` / `OnEventAvailable` to script the event behaviours
<br>![image](https://github.com/user-attachments/assets/6fa123a3-1bbb-4307-b0e9-6eba3a1b9eaa)
![image](https://github.com/user-attachments/assets/7ded74af-9436-4365-915f-dad0b5b9fbca)

Define possible events for each [Scenario](https://github.com/smkrexus/GGJ2024-UE5/wiki/Guides/_edit#defining-scenarios-and-objectives) using `DA_ScenarioDefinition`
<br>![image](https://github.com/user-attachments/assets/60f61125-2f2e-43ff-b5bb-3d21f740a8b5)

Call `BeginEvent`/`ClearEvent` to start / stop event
<br>![image](https://github.com/user-attachments/assets/0cec4dbb-7fb2-47c8-9929-ebf7a3aea5ea)

Define `GameEventAttributes` in `GameStateCustom` that can be modified by various sources. Extends from `StatComponent`
<br>![image](https://github.com/user-attachments/assets/58ae8f70-cb16-42f0-9c9f-6754cbe6231b)

> [!TIP]
> `GameEvents` can modify `GameEventAttribute` which can be used to trigger event changes
<br>![image](https://github.com/user-attachments/assets/a9333f2b-f581-4b92-b212-d7bd0b3baf5a)

Actors can attach `Reporter_GameEvents` and define event filter tags. Add Event -> `OnEventStart` / `OnEventEnd`
<br>![image](https://github.com/user-attachments/assets/920d78cf-a77f-40ed-8f2a-ddd787e7ee86)
<br>![image](https://github.com/user-attachments/assets/6fd654ca-b925-46fd-87dd-f357de654784)

# Time of Day
Actors can attach `TimeOfDayReporter`. Add Event -> `OnReportTimeOfDay` / `OnPushReminder`
<br>![image](https://github.com/user-attachments/assets/734bdf58-e6f3-4d09-ae34-61e2982384ed)
> [!TIP]
> Call SetReminder on `TimeOfDayReporter` to define when `OnPushReminder` fires
<br>![image](https://github.com/user-attachments/assets/21a94ed5-ea3f-4867-ac50-a884940788d9)

# Guide Alerts
A list of alerts to use within above documentation
> [!NOTE]  
> Highlights information that users should take into account, even when skimming.

> [!TIP]
> Optional information to help a user be more successful.

> [!IMPORTANT]  
> Crucial information necessary for users to succeed.

> [!WARNING]  
> Critical content demanding immediate user attention due to potential risks.

> [!CAUTION]
> Negative potential consequences of an action.