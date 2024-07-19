# 1. Setup your project
## Visual Studio (or any c# editor)
If you use Visual Studio 2022 choose: home -> new Project -> class library -> Framework: .NET Standart 2.1
Than in your project Dependencies -> Add Assembly Reference -> and add: 
- **OSML.dll** -> OSML mod folder
- **OSLoader.dll** -> OSLoader folder
- **Newtonsoft.Json.dll** -> OSLoader folder
- **Assembly-Charp.dll** -> Obenseuer/Obenseuer_Data/Managed
- **UnityEngine.CoreModule.dll** -> Obenseuer/Obenseuer_Data/Managed ⚠Make sure the DLL is complete and not stripped!⚠

If your not using Visual Studio, just make sure that u add the Dependencies and chose the right Framework

## Unity
1. Download Unity ``2019.4.40f1``
2. Create an empty Unity project with version ``2019.4.40f1``
3. create folder ``Assets/Editor`` & folder ``Assets/AssetBundles``
4. create in the Editor folder ``CreateAssetBundles.cs``
### CreateAssetBundles.cs
```c#
using UnityEditor;

public class CreateAssetBundles
{
    [MenuItem("Assets/Build AssetBundles")]
    static void BuildAllAssetBundles()
    {
        BuildPipeline.BuildAssetBundles("Assets/AssetBundles", BuildAssetBundleOptions.ChunkBasedCompression, BuildTarget.StandaloneWindows64);
    }
}
```

# 2. Create the Asset Bundle
1. create an empty Gameobject ``<youre-furniture-name>_prefab``
2. add a ``MeshRenderer``, ``MeshFilter`` & ``BoxCollider`` Component and configer these (set your mesh and material)
3. duplicate ``<youre-furniture-name>_prefab`` and rename the ``_prefab`` to ``_previewPrefab``
4. add to the ``previewPrefab`` a ``Rigidbody`` and tick ``isKinematic``
5. tick the ``isTrigger`` box in the ``BoxCollider`` on the ``previewPrefab``
6. make both to prefabs and add them in the bottom right to a AssetBundle named ``<youre-furniture-name>`` or whatever name you like
7. import an image to unity and set it to ``Sprite & UI``, name it ``<youre-furniture-name>_img`` and also add it to the AssetBundle
8. now do a right-click on the asset folder and press ``Build AssetBundles``
9. go to ``Assets/AssetBundles`` and safe ``<youre-furniture-name>`` somewhere you remember, we will need it later!

# 3. Create the Mod.dll
1. Create a normal ``OSLoader`` Mod
2. than where ever you like to add the furniture to the player write the following code block:
```c#
string path = Path.Combine(
    Assembly.GetExecutingAssembly().Location.Substring(0, Assembly.GetExecutingAssembly().Location.Length - 13), // set "13" to the length of youre dll name plus .dll 
    "<youre-furniture-name>.json"
);

if (File.Exists(path))
{
    try
    {
        string rawFurnitureConfig = File.ReadAllText(path);

        FurnitureConfig? furnitureConfig = JsonConvert.DeserializeObject<FurnitureConfig>(rawFurnitureConfig);
        if (furnitureConfig != null)
        {
            furnitureConfig.assetBundlePath = path.Substring(0, path.Length - Path.GetFileName(path).Length) + furnitureConfig.assetBundlePath;
            Furniture f = FurnitureCreator.FurnitureConfigToFurniture(furnitureConfig);
            f.addressableAssetPath = $"OSML_Furniture<#>{path}";

            f.GiveItem(); // If you want to give it to the player for free! else parse the Furniture somewhere you need it
        }
    }
    catch (Exception e)
    {
        Debug.LogError(e);
    }
}
```

When your ready with your code, compile it and add it into a OSLoader mods folder like usual

# 4. Setup the mods folder
1. right now your mods folder should just contain your mod.dll, info.json & config.json
2. add a ``<youre-furniture-name>.json`` file and configer it. *If you dont know what to do, take a look at [Furniture Config](https://github.com/BoettcherDasOriginal/OSML_ObenseuerSimpleModdingLibrary/wiki/Furniture#furniture-config) for more info!*
3. set following properties like this:
- **assetBundlePath:** ``<youre-furniture-name>`` or the name/path of/to your AssetBundle file
- **imageName:** ``<youre-furniture-name>_img``
- **prefabName:** ``<youre-furniture-name>_prefab``
- **previewPrefabName:** ``<youre-furniture-name>_previewPrefab``
4. put the AssetBundle from the third step into the mods folder or to the at ``assetBundlePath`` specified path

# 5. Finish
Your Furniture should work and get loaded when you load a safe!

If you want to add it to a shop, see [Furniture Shop Restock Handler](https://github.com/BoettcherDasOriginal/OSML_ObenseuerSimpleModdingLibrary/wiki/Furniture#furniture-shop-restock-handler) for more info!

**IMPORTANT:** AssetBundles DONT accept CUSTOM Scripts! See [Furniture Handler](https://github.com/BoettcherDasOriginal/OSML_ObenseuerSimpleModdingLibrary/wiki/Furniture#furniture-handler) for custom script adding!