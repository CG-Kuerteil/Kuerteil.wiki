## General Information
First of all, here are the three important Scene Indexes, which are fixed. Keep them in mind when switching scenes.

2. Index -> Jump&Run
3. Index -> Kampf
4. Index -> Raetsel

Each Minigame Scene has its own folder, you can find them right here: [Scenes](https://github.com/CG-Kuerteil/Kuerteil/tree/main/Assets/Scenes).

When entering a Minigame scene through a portal the Singleton: [GameControl](https://github.com/CG-Kuerteil/Kuerteil/blob/main/Assets/Prefabs/GameControl.prefab) spawnes a new Prefab which acts as a MiniGameControler for the individual Scene. The Prefabs for each Scenes are located in each Minigame Scene folder. The MinigameController has a script called MinigameController.cs attached, which stores local data that is only used in the minigame.
The Script has a Method called: `MinigameWon()`, which is called when the Minigame is succesfully done. The funcion instantiates the _TeleporterPref Gameobject. This is the corresponding teleporter that teleports the player back to the main Scene (index 1.). The Location of every teleporter is here: [Teleporter](https://github.com/CG-Kuerteil/Kuerteil/tree/kampf-minispiel/Assets/Prefabs/Portale).
The Scritp also has a function called: `Died()`, which decrements the `_NumberOfTries `member of the GameControl instance.
Once `_NumberOfTries` is below `0`, MinigameGameControl calls the public method `GameOver()` at GameControl. 

Each Minigame Scene template already contains a PlayerSpawner GameObject, which spawnes the Player at the `_SpawnPosition` member. (Default is Vector3.zero = (0,0,0)).

The Player (Pref located [here](https://github.com/CG-Kuerteil/Kuerteil/blob/main/Assets/ModularFirstPersonController/FirstPersonController/FirstPersonController.prefab) ) now has the Script PlayerHealthController attached, which contains the three functions:

* `GetHealth(float amount)` //e.g. picking up Health drops
* `TakeDamage(float amount)` //taking damage from enemys (or fire)
* `Revive()` //Set player Health to `_HP_Max`

which you can use to interact with the players health. The [HEaltController](https://github.com/CG-Kuerteil/Kuerteil/blob/kampf-minispiel/Assets/ModularFirstPersonController/FirstPersonController/PlayerHealthController.cs) contains the Health variable: `public float _HP = 100f;`.

## Developing a Minispiel Scene
Please keep in mind, that the GameOBject `GameControl` may only exist once and is only in each Minigame Scene for developing prupose. Later, when Minigame developing is over, there will be only one GameControl prefab, which will be spawned when entering Main Scene (index 1) the first time.
![Pseudo FlowChart](https://github.com/CG-Kuerteil/Kuerteil/blob/kampf-minispiel/Assets/Media/Download.png)