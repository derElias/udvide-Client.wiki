[<div align="left">Back To: DeleteButton](https://github.com/derElias/udvide-Client/wiki/DeleteButton) 

---

# DeleteHandler

`public class DeleteHandler : MonoBehaviour`  
Script to toggle a confirm window and to delete Targets from the history  
Component of: [[DeleteHandler|AR Scene#deletehandler]]  
[Sourcecode]()

# Summary

## Fields  
|Access|Type|Name|Comment|
|---|---|---|---|
|public|[GameObject](https://www.google.de/search?q=unity+gameobject&ie=utf-8&oe=utf-8&client=firefox-b&gfe_rd=cr&ei=erlfWd6QNMmK8Qeq2ZfQBw)|[deleteConfirmWindow](#deleteconfirmwindow)|The window to toggle|
|public|[Text](https://unity3d.com/de/learn/tutorials/topics/user-interface-ui/ui-text)|[message](#message)|A reference to the textfield that showns the delete message|
|public|[[HistoryScrollList|HistoryScrollList]]|[scrollList](#scrolllist)|The scroll list to update the view after deleting a target|
|private|string|[targetName](#targetname)|The name of the Target that should get deleted|

## Methods

|Access|Returns|Method|Comment|
|---|---|---|---|
||void|[Update()](#update)|Close the [deleteConfirmWindow](#deleteconfirmwindow), when it was not clicked|
|public|void|[DeleteYes()](#deleteyes)|Delete the Target|
|public|void|[DeleteNo()](#deleteno)|close the [deleteConfirmWindow](#deleteconfirmwindow)|
|public|void|[Setup(string targetName)](#setup)|Setup the DeleteHandler|	
|private|bool|[ClickedWindowOrChild()](#clickedwindoworchild)|checks if the last click was on the [deleteConfirmWindow](#deleteconfirmwindow)|

# Fields

### deleteConfirmWindow
`public GameObject deleteConfirmWindow`  
The window that will be opend/closed  
In our case, the GameObject [[DeleteConfirmWindow|AR Scene#deleteconfirmwindow]]

### message
`public Text message`  
The text that showns the message for the deletion  
In our case, [[Message|AR Scene#message]]

### scrollList
`public HistoryScrollList scrollList`  
The scroll list to update the view after deleting a target.  
In our case, a reference to the [[HistoryScrollList|HistoryScrollList]] Component of [[Content|AR Scene#content]]

### targetName
`private string targetName`  
The name of the Target that should get deleted

# Methods

### Update
`void Update()`
Checks where the user clicked last. Closes the DeleteConfirmWindow if the click was not on the window, its children objects or the DelteButton that calls the window.  

### DeleteYes
`public void DeleteYes()`  
Delete the Target in the History with targetName as its name, close the DeleteConfirmWindow and Refresh the Button Scroll View.

### DeleteNo
`public void DeleteNo()`  
close [delteConfirmWindow](#deleteconfirmwindow).

### Setup
`public void Setup(string targetName)`  
Put the name of the Target in targetName, change the text in message accordingly and set [deleteConfirmWindow](#deleteconfirmwindow) active.

|Parameters||
|---|---|
|targetName|string: Name of the [[Target|Target]] that should get deleted|

### ClickedWindowOrChild
`private bool ClickedWindowOrChild()`
Returns true when the last clicked Gameobject was [deleteConfirmWindow](#deleteconfirmwindow) or one of its children, else return false.

|Returns||
|---|---|
|bool|true when the last clicked GameObject was the [deleteConfirmWindow](#deleteconfirmwindow) or one of its children|

---

[<div align="right">Go To: HistoryScrollList](https://github.com/derElias/udvide-Client/wiki/HistoryScrollList)