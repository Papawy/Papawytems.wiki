# Items functions

***

### Creation/Destruction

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

***

### Positions & Rotations

* **SetItemPos**

    `SetItemPos(itemID, Float:posx, Float:posy, Float:posz)`

Set item positions when it is shown.

_return_ :
  0 if item is not found, or 1 otherwise.

* **GetItemPos**

    `GetItemPos(itemID, &Float:posx, &Float:posy, &Float:posz)`

Get item positions.

_return_ :
  0 if item is not found, or 1 otherwise.

* **SetItemRot**

    `SetItemRot(itemID, Float:rotx, Float:roty, Float:rotz)`

Set item rotations when it is shown.

_return_ :
  0 if item is not found, or 1 otherwise.

* **GetItemRot**

    `GetItemRot(itemID, &Float:rotx, &Float:roty, &Float:rotz)`

Get item rotations.

_return_ :
  0 if item is not found, or 1 otherwise.

***

### Item Name

* **SetItemName**

    `SetItemName(itemID, itemName[])`

Set item name.

_return_ :
  0 if item is not found, or 1 otherwise.

* **SetItemDefaultName**

    `SetItemDefaultName(itemID)`

Set item default name (name defined by schema name).

_return_ :
  0 if item is not found, or 1 otherwise.

* **GetItemName**

    `GetItemName(itemID, itemName[], len = sizeof(itemName))`

Get item name.

_return_ :
  0 if item is not found, or 1 otherwise.