All the cheat codes for testing in Unreal Engine. To open the console, press " ` " at the top left of your keyboard before typing the following messages.

Example:
<br><img src="https://github.com/user-attachments/assets/c5f970d2-4760-407c-921a-19c84d577ac0" width="500"/>

## Gameplay codes
|Code|Parameter|Result|
|---|---|---|
| DEV_DisableJointRequirement |  Enable/Disable: 0/1 or true/false | Bypass requirements when interacting with joints |
|   |   |   |
|   |   |   |


## Adding Cheats
1. Create an exec function<br>
![image](https://github.com/user-attachments/assets/88350bce-a6b5-4b27-b15d-28afcd17339c)

2. Add / Remove cheat flag on GM_GGJ2024_Base (GameMode)<br>
![image](https://github.com/user-attachments/assets/65c54222-7547-497e-9178-70eeca5394b7)

3. Verify cheat using IsCheatEnabled through BPI_CheatInterface on GameMode<br>
![image](https://github.com/user-attachments/assets/9cab83f0-4c9b-455c-8e6b-576928d9cfd9)

