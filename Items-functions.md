# Items functions

***

* **CreateItem**

    `CreateItem(schemaID)`

Create a new item with a specified itemSchema.

_return_ :
 New created item ID.

* **CreateItemEx**

    `CreateItemEx(schemaID, Float:posx, Float:posy, Float:posz, Float:rotx, Float:roty, Float:rotz)`

Create a new item with a specified itemSchema and positions.

_return_ :
 New created item ID.

* **DestroyItem**

    `DestroyItem(itemID)`

Destroy a specified item.

_return_ :
 0 if item is not found, 1 if item is removed.

* **SetItemPos**

    `SetItemPos(itemID, Float:posx, Float:posy, Float:posz)`

Set item position when it is shown.

_return_ :
  0 if item is not found, or 1 otherwise.