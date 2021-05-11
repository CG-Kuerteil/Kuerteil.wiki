First of all, here are the three important Scene Indexes, which are fixed. Keep them in mind when switching scenes.
* MainMenu -> Index 0
* MainScene -> Index 1
* Jump&Run -> Index 2
* Kampf -> Index 3
* Raetsel -> Index 4

Each Minigame Scene has its own folder, you can find them right here: [Scenes](https://github.com/CG-Kuerteil/Kuerteil/tree/main/Assets/Scenes).

When entering a Minigame scene through a portal the Singleton: [GameControl](https://github.com/CG-Kuerteil/Kuerteil/blob/main/Assets/Prefabs/GameControl.prefab) spawnes a new Prefab which acts as a MiniGameControler for the individual Scene. The Prefabs for each Scenes are located in each Minigame Scene folder. The MinigameControllers store local data which is only used in the minigame.
Each Minigame Scene template already contains a PlayerSpawner GameObject, which spawnes the Player at the _SpawnPosition member. (Default is Vector3.zero = (0,0,0).

