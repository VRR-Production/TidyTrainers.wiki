> This page reviews saving *prefabs*, organization, and exporting *.unitypackages*.

Each prefab is a pre-arranged game object that can be dragged and dropped into the scene ready-to-go. There may be minor variable adjustments depending on the asset, but otherwise all intended components are already added to the game object.

## SAVING PREFABS
Drag the desired **game object** from the scene **Hierarchy** to the **Prefabs** folder in the **Project** window.
![](https://github.com/VRR-Production/TidyTrainers/blob/Programming/Unity_Development/Kailani/PrefabsProcessReference.jpg)

## ORGANIZATION & NAMING CONVENTIONS
It's okay to have things nested in each other. If a prefab requires multiple layers of game objects, that is completely acceptable. As long as they're programmed and set up to behave as they're intended, then it doesn't matter how many nested objects you have. Be sure to nest things intelligently.

Example:
![](https://github.com/VRR-Production/TidyTrainers/blob/Programming/Unity_Development/Kailani/PrefabsProcessReference2.jpg)

Stay organized and name things appropriately. Follow the naming conventions already set forth in the prefabs folder. Match the convention. Also ensure that the prefabs make it to the appropriate folder. Same goes for any additional assets related to your prefab. Make sure models, sprites, audioclips, materials, textures, etc make it to the appropriate folder. 

Loose, randomly placed assets in the Project/Asset folder make implementation more difficult than it has to be, especially with a project of this size. I'd prefer to be able to find assets quickly, thus ORGANIZE + NAME YOUR ASSETS APPROPRIATELY.

## Exporting .unitypackages
1. Select the desired prefabs you would like to export in the Project/Assets window. Any assets associated with the prefab will automatically be added (Unity will find the dependent assets for you).

2. Right click the assets, select **Export Package**, then export

NOTE: I'd prefer you guys not try to manually remove things that Unity claims are dependents of the prefabs, but if you're 100% sure you won't need a asset that Unity claims is a dependent asset, feel free to remove it from the .zip. Otherwise, don't worry about it. As long as we're all using the same base project, then it should recognize if I already have a particular asset.

