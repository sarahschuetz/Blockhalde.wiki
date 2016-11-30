## Crafting

Example of crafting json file defining the crafting receipts.
Meant to be modified manually.

```json
{
	"crafting": {
		"receipt": {
			"ingredients" : {
				"stoneblock" : {
				 	"pos": [0,0],
				 	"amount": 1
				 },
				"woodblock" : {
				 	"pos": [1,0],
				 	"amount": 1
				}
			},
			"resultTypeID" : "lasergun"
		},
		"receipt": {
			"ingredients" : {
				"woodblock" : {
				 	"pos": [0,0],
				 	"amount": 1
				 },
				"woodblock" : {
				 	"pos": [0,1],
				 	"amount": 1
				}
			},
			"resultTypeID" : "woodplank"
		}
	}
}
```

## Item Types
Example of the json file defining all the item types. It defines all available item types and holds all static information like the maximum stack height or image file.
Meant to be modified manually.

```json
{
	"itemtypes" : {
		"type" : {
			"typeID": "stoneblock",
			"category": "block",
			"name": "Stone Block",
			"maxStackHeight": 64,
			"hasWear": false,
			"image": "items/stoneblock.png",
		},

		"type" : {
			"typeID": "woodblock",
			"name": "Wood Block",
			"category": "block",
			"maxStackHeight": 64,
			"hasWear": false,
			"image": "items/woodblock.png",
		},

		"type" : {
			"typeID": "lasergun",
			"name": "Laser Gun",
			"category": "tool",
			"maxStackHeight": 1,
			"hasWear": true,
			"image": "items/lasergun.png",
		}
	}
}
```
## Inventory
The json representation of a players inventory.
Only meant to be created programmatically for saving and loading.


```json
{
	"inventory" : {
		"items" : {
			"item" : {
				"pos" : [1,2],
				"typeID" : "woodblock",
				"stackHeight" : 3
			},
			"item" : {
				"pos" : [0,3],
				"typeID" : "lasergun",
				"wear": 1.0,
			}
		}
	}
}
```