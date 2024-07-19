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