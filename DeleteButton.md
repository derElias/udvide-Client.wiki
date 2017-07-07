[<div align="left">Back To: SimpleCloudHandler](https://github.com/derElias/udvide-Client/wiki/SimpleCloudHandler)

---

# DeleteButton

`public class DeleteButton : MonoBehaviour`  
Script for a UIButton to start the deleting process of a Target  
Component of [[DeleteButton|Prefabs#deletebutton]]  
[Sourcecode]()

# Summary

## Fields  
|Access|Type|Name|Comment|
|---|---|---|---|
|public|[Button](https://docs.unity3d.com/ScriptReference/UI.Button.html)|[deleteButton](#deletebutton)|The Delete Button itself|
|public|[[LoadContentButton|LoadContentButton]]|[loadContentButton](#loadContentButton)|A reference to the [[LoadContentButton|LoadContentButton]] component of a Gameobject|
|private|[[DeleteHandler|Prefabs#deletehandler]]|[deleteHandler](#deleteHandler)|The Component [[DeleteHandler|DeleteHandler]] of the GameObject [[DeleteHandler|Prefabs#deletehandler]]|

## Methods

|Access|Returns|Method|Comment|
|---|---|---|---|
||void|Start()|set a listener for [deleteButton](#deletebutton)|
|public|void|HandleClick()|sets the targetName for [deleteHandler](#deletehandler)|

# Fields

### deleteButton
`public Button deleteButton`  
A reference to the Button script of the button itself

### loadContentButton
`public LoadContentButton loadContentButton`  
A reference to the [[LoadContentButton|LoadContentButton]] component of a Gameobject (in our case, the parent GameObject [[LoadContentButton|Prefabs#loadcontentbutton]])

### deleteHandler
`private DeleteHandler deleteHandler`  
The Component [[DeleteHandler|DeleteHandler]] of GameObject [[DeleteHandler|Prefabs#deletehandler]]

# Methods

### Start
`void Start()`  
adds a listener to the [deleteButton](#deletebutton) that calls [HandleClick()](#handleclick) whenever the button gets pushed

### HandleClick
`public void HandleClick()`  
Takes the target name from [loadContentButton](#loadcontentbutton).nameLabel to set the [[targetName|DeleteHandler#targetname]] for [delteHandler](#deletehandler)

---

[<div align="right">Go To: DeleteHandler](https://github.com/derElias/udvide-Client/wiki/DeleteHandler)