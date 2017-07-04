[<div align="left">Back To: DeleteButton](https://github.com/derElias/udvide-Client/wiki/DeleteButton)   

---

* WIP * WIP * WIP * WIP * WIP *

# DeleteHandler

`public class DeleteHandler : MonoBehaviour`  


# Summary

## Fields  
|Access|Type|Name|Comment|
|---|---|---|---|
|||||
|||||

## Methods

|Access|Returns|Method|Comment|
|---|---|---|---|
|||||
|||||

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

---

[<div align="right">Go To: HistoryScrollList](https://github.com/derElias/udvide-Client/wiki/HistoryScrollList)