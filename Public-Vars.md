## Public Vars
Public Vars are public OSML variables which will help your mod to add content to *Obenseuer* without conflicts!

## Current Vars
- **version:** The current running OSML version
- **~isInitialized:~** is OSML initialized?
- **lastLoadedScene:** The build index of the last scene during the "SceneManager.sceneLoaded" callback
- **firstUpdateFinished:** The ``SceneRuntimeObject`` finished the first delayed Update call. <br> You want to execute your mod logic after this ``if (firstUpdateFinished == true) { // your mod logic! }`` to make sure that all game logic is already initialized!

## Methods
- **AddFurnitureHandlers:** Gets all FurnitureHandler methods defined in the given Type: type and registers them for the Handler callback
- **AddFurnitureShopRestockHandlers:** Gets all FurnitureShopRestockHandler methods defined in the given Type: type and registers them for the Handler callback