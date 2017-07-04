* WIP * WIP * WIP * WIP * WIP *

# DeleteButton

`public class DeleteButton : MonoBehaviour`  
Is a component of the gameobject [[DeleteButton|Prefabs#deletebutton]]

# Summary

## Fields  
|Access|Type|Name|Comment|
|---|---|---|---|
|public|Button|deleteButton|An object of Button (script)|
|public|LoadContentButton|loadContentButton|An object of [[LoadContentButton|LoadContentButton]]|
|private|DeleteHandler|deleteHandler|An object of [[DeleteHandler|Prefab#deletehandler]]|

## Methods

|Access|Returns|Method|Comment|
|---|---|---|---|
||void|Start()||
|public|void|HandleClick()||

# Fields

`public Button deleteButton`  
An Object of Button (script)

`public LoadContentButton loadContentButton`  
An object of [[LoadContentButton|LoadContentButton]

`private DeleteHandler deleteHandler`  
An object of [[DeleteHandler|DeleteHander]]

# Methods

### Start
`void Start()`  

adds a listener to the button that calls [HandleClick()](#handleclick) whenerver the button gets pushed

### HandleClick
`public void HandleClick()`
