[<div align="left">Back To: DeleteButton](https://github.com/derElias/udvide-Client/wiki/DeleteButton) 

---

# DeleteHandler

`public class DeleteHandler : MonoBehaviour`  
Script to toggle [[DeleteConfirmWindow|AR Scene#deleteconfirmwindow]] and to delete Targets from the history  
Component of: [[DeleteHandler|AR Scene#deletehandler]]  
[Sourcecode]()

# Summary

## Fields  
|Access|Type|Name|Comment|
|---|---|---|---|
|public|GameObject|[deleteConfirmWindow](#deleteconfirmwindow)|The GameObject [[DeleteConfirmWindow|AR Scene#deleteconfirmwindow]]|
|public|Text|[message](#message)|The text shown by [[Message|AR Scene#message]]|
|public|[[[[HistoryScrollList|HistoryScrollList]]|[scrollList](#scrolllist)|A reference to the [[HistoryScrollList|HistoryScrollList]] Component of [[Content|AR Scene#content]]|
|private|string|[targetName](#targetname)|The name of the Target that should get deleted|

## Methods

|Access|Returns|Method|Comment|
|---|---|---|---|
||void|[Update()](#update)|Close the DeleteConfirmWindow, when it was not clicked|
|private|bool|[ClickedWindowOrChild()](#clickedwindoworchild)|checks if the last click was on the DeleteConfirmWindow|
|public|void|[DeleteYes()](#deleteyes)|Delete the Target|
|public|void|[DeleteNo()](#deleteno)|close the DeleteConfirmWindow|
|public|void|[Setup(string targetName)](#setup)|Setup the DeleteHandler|	

# Fields

### deleteConfirmWindow
`public GameObject deleteConfirmWindow`  
The GameObject [[DeleteConfirmWindow|AR Scene#deleteconfirmwindow]]

### message
`public Text message`  
The text shown by [[Message|AR Scene#message]]

### scrollList
`public HistoryScrollList scrollList`  
A reference to the [[HistoryScrollList|HistoryScrollList]] Component of [[Content|AR Scene#content]]

### targetName
`private string targetName`  
The name of the Target that should get deleted

# Methods

### Update
`void Update()`
Checks where the user clicked last. Closes the DeleteConfirmWindow if the click was not on the window, its children objects or the DelteButton that calls the window.  

### ClickedWindowOrChild
`private bool ClickedWindowOrChild()`
Returns true when the last clicked Gameobject was the DeleteConfirmWindow or one of its children, else return false.

|Returns||
|---|---|
|bool|true when the last clicked GameObject was the DeleteConfirmWindow or one of its children|

### DeleteYes
`public void DeleteYes()`  
Delete the Target in the History with targetName as its name, close the DeleteConfirmWindow and Refresh the Button Scroll View.

### DeleteNo
`public void DeleteNo()`  
close the DelteConfirmWindow.

### Setup
`public void Setup(string targetName)`  
Put the name of the Target in targetName, change the text in message accordingly and set the DeleteConfirmWindow active.

|Parameters||
|---|---|
|targetName|string: Name of the Target that should get deleted|

---

[<div align="right">Go To: HistoryScrollList](https://github.com/derElias/udvide-Client/wiki/HistoryScrollList)