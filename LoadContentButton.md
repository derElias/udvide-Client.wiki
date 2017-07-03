# LoadContentButton

`public class LoadContentButton : MonoBehaviour`  
This Script provides functionality for the Button

# Summary

## Fields  
|Access|Type|Name|Comment|
|---|---|---|---|
|public|[Button](https://docs.unity3d.com/ScriptReference/UI.Button.html)|button|The Button itself|
|public|Text|nameLabel|The text on the Button|
|private|Target|target|The Target the Button was made for|
|private|HistoryScrollList|scrollList|A reference to the HistoryScrollList|

## Methods

|Access|Returns|Method|Comment|
|---|---|---|---|
||void|[Start()](#start)|Start is called on the frame when a script is enabled just before any of the Update methods is called the first time|
|public|void|[HandleClick()](#handleclick)||
|public|void|[Setup(Target currentTarget, HistoryScrollList currentScrollList)](#setup)||

# Fields

### button
`public [Button](https://docs.unity3d.com/ScriptReference/UI.Button.html) button`
The Button gameobject for this class

### nameLabel
`public Text nameLabel`
The text that gets displayed on the Button

### target
`private Target target`
The Target the Button was made for

### scrollList
`private HistoryScrollList scrollList`
A reference to the HistoryScrollList, which will contains all LoadContentButtons

# Methods

### Start
`void Start()`

### HandleClick
`public void HandleClick()`

### Setup
`public void Setup(Target currentTarget, HistoryScrollList currentScrollList)`
