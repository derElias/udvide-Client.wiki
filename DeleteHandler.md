* WIP * WIP * WIP * WIP * WIP *

# DeleteHandler

`public class DeleteHandler : MonoBehaviour`  
Script to toggle [[DeleteConfirmWindow|AR Scene#deleteconfirmwindow]] and to delete Targets from the history  
Component of: [[DeleteHandler|AR Scene#deletehandler]]  
[Sourcecode]()

# Summary

## Fields  
|Access|Type|Name|Comment|
|---|---|---|---|
|public|GameObject|deleteConfirmWindow||
|public|Text|message|The text in [[|AR Scene#message]]|
|public|HistoryScrollList|scrollList||
|private|string|targetName||

## Methods

|Access|Returns|Method|Comment|
|---|---|---|---|
|public|void|DeleteYes()||
|public|void|DeleteNo()||
|public|void|Setup(string targetName)||	

# Fields

`public Transform contentPanel`  
A reference to itself

`public SimpleObjectPool buttonObjectPool`  
A reference to ButtonObjectPool

# Methods

### Start
`void Start()`  
Calls RefreshDisplay()

### RefreshDisplay
`public void RefreshDisplay()`  
Removes all Buttons from the scroll View and then adds a Button for each Target in the targetHistory.json file

### AddButtons
`private void AddButtons()`  
Adds a Button for each target in the history
