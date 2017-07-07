[<div align="left">Back To: DeleteHandler](https://github.com/derElias/udvide-Client/wiki/DeleteHandler) 

---

# HistoryScrollList

`public class HistoryScrollList : MonoBehaviour`  
The scroll view that handles the [[LoadContentButtons|LoadContentButton]] for the History.  
Component of [[Content|AR Scene#content]]  
[Sourcecode]()

# Summary

## Fields  
|Access|Type|Name|Comment|
|---|---|---|---|
|public|[Transform](https://docs.unity3d.com/ScriptReference/Transform.html)|[contentPanel](#contentpanel)|The parent for the created buttons|
|public|[[SimpleObjectPool|SimpleObjectPool]]|[buttonObjectPool](#buttonobjectpool)|A reference to a SimpleObjectPool|
|public|TextMeshProUGUI|[historyText](historytext)|A textfield for the history text|

## Methods

|Access|Returns|Method|Comment|
|---|---|---|---|
||void|[Start()](#start)|Calls [RefreshDisplay()](#refreshdisplay)|
|private|void|[AddButtons()](#addbuttons)|Adds a button for each [[Target|Target]] in the history|
|private|void|[RemoveButtons()](#removebuttons)|Deletes all buttons that are in the current scroll view|
|public|void|[RefreshDisplay()](#refreshdisplay)|calls RemoveButtons() then AddButtons()|
|public|void|[SetText(string text)](#settext)|set the text for the historyText|

# Fields

### contentPanel
`public Transform contentPanel`  
The parent for the created buttons

### buttonObjectPool
`public SimpleObjectPool buttonObjectPool`  
A reference to a SimpleObjectPool, that will be used for the creation/deletion of a button

### historyText
`public TextMeshProUGUI historyText`  
A textfield for the history text

# Methods

### Start
`void Start()`  
Calls [RefreshDisplay()](#refreshdisplay)

### AddButtons
`private void AddButtons()`  
Adds a Button for each target in the history, while the newest targets are at the top

### RemoveButtons
`private void RemoveButtons()`  
Deletes all buttons that are in the current scroll view

### RefreshDisplay
`public void RefreshDisplay()`  
Removes all Buttons from the scroll View and then adds a Button for each Target in the targetHistory.json file

### SetText
`public void SetText(string text)`  
set the text in [historyText](#historytext)

|Parameters||
|---|---|
|text|string: the text for the history|
---

[<div align="right">Go To: ImportLastTarget](https://github.com/derElias/udvide-Client/wiki/ImportLastTarget)