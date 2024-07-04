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
7. import an image to unity and set it to ``Sprite & UI`` and also add it to the AssetBundle