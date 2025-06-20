> [!IMPORTANT]
> All the cheat codes for testing in Unreal Engine. To open the console, press " ` " at the top left of your keyboard before typing the following messages.
>
> Example:
> <br><img src="https://github.com/user-attachments/assets/c5f970d2-4760-407c-921a-19c84d577ac0" width="500"/>

## Gameplay codes
|Code|Input Parameter|Options|Result|
|---|---|---|---|
| DEV_DisableJointRequirement |  0/1 or true/false | Enable/Disable | Bypass requirements when interacting with joints |
| DEV_LockMiniGameRating  | 0/1/2 | Bad/Good/Excellent  |  Lock mini game rating when it ends based on given input |
| DEV_UnlockMiniGameRating  |  |  | Disables LockMiniGameRating cheat  |
| DEV_SetTimeScale | 0 - 10 | Time speed factor | Change time scaling for custom components, does not change world time scale |
| uct_SetTrailerMode | 0/1  | Enable / Disable `Input H` | Hides UI & FPS elements  |
| cheats:GameEvents | ScenarioEventTag, CommandName | Starts/Clears event | Refer to [Info-GameEvents](https://github.com/smkrexus/GGJ2024-UE5/wiki/Cheat-codes#info---game-events) |
| cheats:GameEvents:Level | ScenarioEventTag, 0-5 | Sets intensity of event | Refer to [Info-GameEvents](https://github.com/smkrexus/GGJ2024-UE5/wiki/Cheat-codes#info---game-events) |
| cheats:GameEvents:New | ScenarioEventTag | Adds a new event at lowest intensity | Refer to [Info-GameEvents](https://github.com/smkrexus/GGJ2024-UE5/wiki/Cheat-codes#info---game-events) |


## Adding Cheats
NOTE: WILL BE CONVERTING TO CHEAT MANAGER ENTIRELY
1. Create an exec function. This function must be in GameMode, not in a component in GameMode / seperate actor
<br>![image](https://github.com/user-attachments/assets/88350bce-a6b5-4b27-b15d-28afcd17339c)

2. Add / Remove cheat flag on GM_GGJ2024_Base (GameMode)
<br>![image](https://github.com/user-attachments/assets/65c54222-7547-497e-9178-70eeca5394b7)

3. Verify cheat using IsCheatEnabled through BPI_CheatInterface on GameMode
<br>![image](https://github.com/user-attachments/assets/9cab83f0-4c9b-455c-8e6b-576928d9cfd9)

### INFO - GAME EVENTS
|Name|Tag|Commands|Intensity Range|
|---|---|---|---|
|Latency|Scenario.GameEvents.Latency|start|1-2|