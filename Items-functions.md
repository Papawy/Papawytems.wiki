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

***

### Item Variables

* **SetItemVar**

    `SetItemVar(itemID, varID[], value)`

Set an item variable. _varID_ is the variable name and value, the... value !

_return_ :
 0 if item is not found, 1 if variable is created, 2 if variable is setted.

* **RemoveItemVar**

    `RemoveItemVar(itemID, varID[])`

Remove an item variable. _varID_ is the variable name.

_return_ :
  0 if item is not found, 1 if variable was removed, 2 if variable was not found.

* **GetItemVar**

    `GetItemVar(itemID, varID[])`

Get . _varID_ is the variable name.

_return_ :
  0 if item is not found or if variable doesn't exist, variable value if variable was found.

***

### Item Properties

* **GetItemType**

    `GetItemType(itemID)`

Get item type.

_return_ :
  0 if item is not found, or type otherwise.

* **GetItemModel**

    `GetItemModel(itemID)`

Get item model.

_return_ :
  0 if item is not found, or model id otherwise.

* **GetItemObjectID**

    `GetItemObjectID(itemID)`

Get item object id inside SAMP server.

_return_ :
  0 if item is not found, or object id otherwise.

* **SetItemDrawDistance**

    `SetItemDrawDistance(itemID, Float:distance)`

Set item draw distance.

_return_ :
  0 if item is not found, or 1 otherwise.

* **GetItemSchemaID**

    `GetItemSchemaID(itemID)`

Get an itemSchema ID of the give item ID.

_return_ :
  -1 if item is not found or itemSchema id if it was found.

***

### Rendering

* **ShowItem**

    `ShowItem(itemID)`

Show item with previously saved positions and rotations.

_return_ :
  0 if item is not found, 2 if it's already shown or 1 otherwise.

* **HideItem**

    `HideItem(itemID)`

Hide item.

_return_ :
  0 if item is not found, 2 if it's already hidden or 1 otherwise.

* **IsItemShown**

    `IsItemShown(itemID)`

Check if item is shown.

_return_ :
  0 is item is not found, 1 if it's shown, or 2 ir it's hidden.