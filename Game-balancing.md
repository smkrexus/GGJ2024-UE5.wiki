## Game Design
### Keybindings [#111](https://github.com/smkrexus/GGJ2024-UE5/issues/111)
| Action    | Keyboard | Controller |
| -------- | ------- | ------- |
| Move  | WASD    | -     |
| Look around | Mouse move     | -     |
| Speak to patient | Hold E     | -     |
| Interact | F     |
| - | -     | -     |

### Items color category [#116](https://github.com/smkrexus/GGJ2024-UE5/issues/116)
| Blue    | Yellow |
| -------- | ------- |
| Hair Curler  | Bonecracker    |
| Massage Gun | -     |
| - | -     |

### Balance values for pressure mini game to reduce frustration and button mashing [#99](https://github.com/smkrexus/GGJ2024-UE5/issues/99#event-16156322110)

Edit values in `B_MiniGameStateComponent_BoneTwister`

![image](https://github.com/user-attachments/assets/aa534373-8f0e-4504-957f-5e3e25e0c7a0)

### Patient Session
Session End Reminder [#109](https://github.com/smkrexus/GGJ2024-UE5/issues/109)
<br>![image](https://github.com/user-attachments/assets/67e30f66-9599-4e1a-b5e2-f56a1346cbe6)
<br>`B_PatientSessionManager`->`ClassDefaults`->`ReminderInterval` (15s default)

### Time of Day Settings
Find `GameTimeOfDay` in `GS_GameStateCustom` to define the day's duration / hours
<br>![image](https://github.com/user-attachments/assets/c93c65b9-8e31-4329-b50a-adbbfedc1811)

## Art
> [!NOTE]
> Use ctrl + P to quickly search blueprints

### Equipment charging states [#115](https://github.com/smkrexus/GGJ2024-UE5/issues/115)
can define icon / color of UI through `DT_ItemRefillSets`

![Image](https://github.com/user-attachments/assets/0de6b86c-6730-4bf3-9c97-8773f1181c3f) 

### Change material color of unsupported item [#114](https://github.com/smkrexus/GGJ2024-UE5/issues/114)
Find `MI_BasicTranslucent_Interact_Unsupported`

![Image](https://github.com/user-attachments/assets/cbb7ce89-59e7-4f8c-9f8b-a4365ddc0e9d)

![Image](https://github.com/user-attachments/assets/ec6c4b2d-986b-437c-8420-0fc547db949c)


### Change the color of refill station states [#113](https://github.com/smkrexus/GGJ2024-UE5/issues/113)
Each station gets to define their own colors. These colors are station specific, a separate task needs to be added for displaying on equipment to match the color 

![Image](https://github.com/user-attachments/assets/65869a3a-dbb1-4fec-bc17-b9b353ccf341)

Below are the refill station status that communicates:
* Default - Match item color type
* Incompatible item - Red
* Compatible item - Same as Default
* Completed - Complete refilling the item

![Image](https://github.com/user-attachments/assets/bc045ad6-32e5-4378-b9ed-c57f6e79105c)


### Change refill poster look [#107](https://github.com/smkrexus/GGJ2024-UE5/issues/107)
Naming convention for texture maps, D = Diffuse (Color), E = Emissive (Glow)

![Image](https://github.com/user-attachments/assets/1c1b3b73-83eb-444a-9a53-1844d93b5d5f)

Change default parameters of refill station poster look

![Image](https://github.com/user-attachments/assets/6ed1540f-0270-4129-b9a8-a65b1747d1f4)

Refill station can determine poster material and transforms per instance

![Image](https://github.com/user-attachments/assets/eee3d462-6b23-4faf-82dd-52db6e8e47e3)


### Update each button to have audio as needed. Tweak any other settings as needed [#100](https://github.com/smkrexus/GGJ2024-UE5/issues/100)
Find `WBP_Button_Base` then add audio in sound click and sound hover

![image](https://github.com/user-attachments/assets/a266af10-8d28-45aa-a88d-8c12170ef2eb)

![Image](https://github.com/user-attachments/assets/4f81f33e-1581-49ef-a18c-c0483955f5e7)
