# Furniture Creator
## Functions
- **NewFurniture:** Setups the right Prefab structure for your *raw* furniture prefabs and returns a OS.Furniture object afterwards
- **FurnitureConfigToFurniture:** Uses a FurnitureConfig (Deserialized ``<furniture>.json``) to create a OS.Furniture using NewFurniture

# Furniture Config
## Properties
- **title:** The name of the furniture
- **details:** A short description of the furniture
- **priceOC:** OC price
- **priceRM:** RM price
- **assetBundlePath:** The location of the AssetBundle, which contains the image,prefab and preview prefab, relative to the .json path
- **imageName:** The name of the sprite in the AssetBundle defined at assetBundlePath
- **prefabName:** The name of the GameObject/Prefab in the AssetBundle defined at assetBundlePath
- **previewPrefabName:** The name of the GameObject/Prefab in the AssetBundle defined at assetBundlePath
- **category:** The category of the Furniture
- **restrictedAreas:** Restricted areas to build the furniture -> Allowed to put everywhere if empty
- **displayStyle:** Should it be positioned like a normal furniture or like a painting or ceiling object?
- **placeType:** Where (Wall, Floor, etc.) can the furniture be placed?
- **displayRotationY:** Display rotation on the Y-Achses

## Example JSON
```json
{
	"title": "Name",
	"details":"Description",

	"priceOC": 0,
	"priceRM": 0,

	"assetBundlePath": "assetBundle",
	"imageName":"asset_img",
	"prefabName":"asset_pre",
	"previewPrefabName":"asset_prepre",
	
	"category": "ALL",
	"restrictedAreas": [
	],
	
	"displayStyle": "Default",
        "placeType": "all",
	"displayRotationY": 0
}
```

## Enums
### Furniture Category
- All
- Chairs
- Tables
- Electronics
- Paintings
- Lights
- Rugs
- Items
- Machines
- Storage
- Clutter
- Beds
- Sofas
- Decoration
- Plants
- Shelves
- Manufacturing
- Growing
- Letters
- Bathroom
- Signs
- Magazines
- Posters

### Furniture Display Style
- Default
- Painting
- Ceiling

### Furniture Building Area
- None
- Stairs
- PlayerApartment
- Workshop
- Outside
- Greenhouse

### Furniture Place Type
- all
- floor
- wall
- ceiling
- floorAndWall

# Furniture Handler
The Furniture Handler Attribute allows you to add custom scripts to your furniture prefab!

The Handler function is called every time the furniture gets loaded!

## Example
```c#
[FurnitureHandler("YourFurnitureName")]
public static Furniture ExampleHandler(Furniture furniture)
{
    // ... -> do something with the fresh loaded furniture like furniture.prefab.AddComponent<T>()

    return furniture;
}
```

# Furniture Shop Restock Handler
The Furniture Shop Restock Handler Attribute allows you to add your furniture every time a restock event occurs

## Enum FurnitureShopName
- **None** -> Debug enum
- **OneStopShop** -> One Stop Shop
- **MoebelmannFurnitures** -> Möbelmann Furnitures
- **SamuelJonasson** -> Jonasson's Shop

## Example
```c#
[FurnitureShopRestockHandler("YoureModNameOrAnyID")]
public static List<BuildingSystem.FurnitureInfo> ExampleFurnitureShopRestockHandler(FurnitureShopName name)
{
    List<BuildingSystem.FurnitureInfo> restock = new List<BuildingSystem.FurnitureInfo>();
    Dictionary<Furniture,int> furnitures = new Dictionary<Furniture,int>();

    // ... -> get & add your custom furniture to furnitures (furnitures.Add(Furniture, amount))

    // Add Furnitures to restock
    foreach(var furPairs in furnitures)
    {
        Furniture f = furPairs.Key;
        int amount = furPairs.Value;

        TaskItem taskItem = (TaskItem)ScriptableObject.CreateInstance(typeof(TaskItem));
        taskItem.itemName = f.title;
        taskItem.itemDetails = f.details;
        taskItem.image = f.image;
        taskItem.itemType = TaskItem.Type.Furnitures;

        restock.Add(new BuildingSystem.FurnitureInfo(f, taskItem, null, amount, null));
    }

    return restock;
}
```