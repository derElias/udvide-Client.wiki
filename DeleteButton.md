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
|public|Button|deleteButton|the Delete Button itself|
|public|[[LoadContentButton|LoadContentButton]]|loadContentButton|the parent button|
|private|[[DeleteHandler|Prefabs#deletehandler]]|deleteHandler|The Component [[DeleteHandler|DeleteHandler]] of GameObject [[DeleteHandler|Prefabs#deletehandler]]|

## Methods

|Access|Returns|Method|Comment|
|---|---|---|---|
|public|void|HandleClick()|sets the targetName for [deleteHandler](#deletehandler)|
||void|Start()|set a listener for [deleteButton](#deletebutton)|

# Fields

### deleteButton
`public Button deleteButton`  
the Delete Button itself

### loadContentButton
`public LoadContentButton loadContentButton`  
the parent button

### deleteHandler
`private DeleteHandler deleteHandler`  
The Component [[DeleteHandler|DeleteHandler]] of GameObject [[DeleteHandler|Prefabs#deletehandler]]

# Methods

### HandleClick
`public void HandleClick()`  
Takes the target name from [loadContentButton](#loadcontentbutton).nameLabel to set the [[targetName|DeleteHandler#targetname]] for [delteHandler](#deletehandler)

### Start
`void Start()`  
adds a listener to the [deleteButton](#deletebutton) that calls [HandleClick()](#handleclick) whenerver the button gets pushed

---

[<div align="right">Go To: DeleteHandler](https://github.com/derElias/udvide-Client/wiki/DeleteHandler)