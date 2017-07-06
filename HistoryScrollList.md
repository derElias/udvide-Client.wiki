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
|public|Transform|[contentPanel](#contentpanel)|The content panel itself|
|public|[[SimpleObjectPool|SimpleObjectPool]]|[buttonObjectPool](#buttonobjectpool)|A reference to ButtonObjectPool|
|public|TextMeshProUGUI|[historyText](historytext)|The [[HistoryText|AR Scene#historytext]]|

## Methods

|Access|Returns|Method|Comment|
|---|---|---|---|
||void|[Start()](#start)||
|public|void|[RefreshDisplay()](#refreshdisplay)|calls RemoveButtons() then AddButtons()|
|private|void|[AddButtons()](#addbuttons)|Adds a button for each [[Target|Target]] in the history|
|private|void|[RemoveButtons()](#removebuttons)|Deletes all buttons that are in the current scroll view|
|public|void|[SetText(string text)](#settext)|set the text for the historyText|

# Fields

### contentPanel
`public Transform contentPanel`  
A reference to itself

### buttonObjectPool
`public SimpleObjectPool buttonObjectPool`  
A reference to ButtonObjectPool

### historyText
`public TextMeshProUGUI historyText`  
A reference to HistoryText

# Methods

### Start
`void Start()`  
Calls RefreshDisplay()

### RefreshDisplay
`public void RefreshDisplay()`  
Removes all Buttons from the scroll View and then adds a Button for each Target in the targetHistory.json file

### AddButtons
`private void AddButtons()`  
Adds a Button for each target in the history, while the newest targets are at the top

### RemoveButtons
`private void RemoveButtons()`  
Deletes all buttons that are in the current scroll view

### SetText
`public void SetText(string text)`  
set the text for the historyText


---

[<div align="right">Go To: ImportLastTarget](https://github.com/derElias/udvide-Client/wiki/ImportLastTarget)