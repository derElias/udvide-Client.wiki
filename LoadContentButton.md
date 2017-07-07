[<div align="left">Go To: ImportLastTarget](https://github.com/derElias/udvide-Client/wiki/ImportLastTarget)

---

# LoadContentButton

`public class LoadContentButton : MonoBehaviour`  
This Script is used for the LoadContentButton. It allows to set the the text of a specific [[Target|Target]] in the history Text.  
Component of [[LoadContentButton|Prefabs#loadcontentbutton]]  
[Sourcecode]()

# Summary

## Fields  
|Access|Type|Name|Comment|
|---|---|---|---|
|public|[Button](https://docs.unity3d.com/ScriptReference/UI.Button.html)|[button](#button)|The button itself|
|public|[Text](https://docs.unity3d.com/ScriptReference/UI.Text.html)|[nameLabel](#namelabel)|The text on the button|
|private|[[Target|Target]]|[target](#target)|target with the text for the history|
|private|[[HistoryScrollList|HistoryScrollList]]|[scrollList](#scrolllist)|A reference to the [[HistoryScrollList|HistoryScrollList]] Component of the parent GameObject [[Content|AR Scene#content]]|

## Methods

|Access|Returns|Method|Comment|
|---|---|---|---|
||void|[Start()](#start)|Calls HandleClick(), when the button gets clicked|
|public|void|[HandleClick()](#handleclick)|Puts the text from target in the history text field|
|public|void|[Setup(Target currentTarget, HistoryScrollList currentScrollList)](#setup)|Sets the values for the fields|

# Fields

### button
`public Button button`  
A reference to the button Script of itself

### nameLabel
`public Text nameLabel`  
The text that gets displayed on the Button

### target
`private Target target`  
The [[Target|Target]] the Button was made for. The button will load the text from this target, which will eventually be put into the textfield for the history

### scrollList
`private HistoryScrollList scrollList`  
A reference to the [[HistoryScrollList|HistoryScrollList]] Component of [[Content|AR Scene#content]], which will be the parent GameObject that contains all LoadContentButtons

# Methods

### Start
`void Start()`  
Adds a Listener to [button](#button), so whenever the button gets clicked call [HandleClick()](#handleclick).

### HandleClick
`public void HandleClick()`  
Puts the Text from target in the history text field.

### Setup
`public void Setup(Target currentTarget, HistoryScrollList currentScrollList)`  
Sets the values for the fields.

|Parameters||
|---|---|
|currentTarget|[[Target|Target]]: The [[Target|Target]]|
|currentScrollList|HistoryScrollList: A reference to the HistoryScrollList, the parent gameobject|


---

[<div align="right">Go To: SimpleObjectPool](https://github.com/derElias/udvide-Client/wiki/SimpleObjectPool)