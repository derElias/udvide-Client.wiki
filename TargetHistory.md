[<div align="left">Go To: TargetContainer](https://github.com/derElias/udvide-Client/wiki/TargetContainer)

---

# TargetHistory

`public static class TargetHistory`  
This class covers methods for the Target History. The history is a JSON File called "targetHistory.json" that gets saved on the external storage of your device. The JSON file contains a [[TargetContainer|TargetContainer]], which lists several [[Targets|Target]].  

# Summary

## Public Static Methods

|Returns|Method|Comment|
|---|---|---|
|void| [AddTarget(Target mTarget)](#addtarget)|Adds a new Target to the history. If a Target with the same name already exists, remove the older Target|
|void |[ClearHistory()](#clearhistory)|Resets the history to an empty list|
|void |[DeleteTarget(string targetName)](#deletetarget)|Deletes a Target from the history|
|bool |[Exists(string targetName)](#exists)|Returns true if a Target with the same name already exists in the history|
|string |[GetHistoryPath()](#gethistorypath)|Returns the storage path of the targetHistory.json file|
|[[Target|Target]] |[GetLastTarget()](#getlasttarget)|Returns the most recently scanned Target|
|[[Target|Target]] |[GetTarget(string targetName)](#gettarget)|Searches for a Target in the targetHistory.json file that has the same name as targetName. If such a Target exists, return it|
|[[TargetContainer|TargetContainer]] |[GetTargetContainer()](#gettargetcontainer)|Returns an Object of TargetContainer that contains all Targets in the current targetHistory.json file|
|List<Target> |[GetTargetList()](#gettargetlist)|Returns a List with all Targets that are currently stored in the targetHistory.json file|
|string |[ReadFromHistory()](#readfromhistory)|Returns the whole text of the targetHistory.json file|
|void |[WriteToHistory (TargetContainer tc)](#writetohistory)|Converts a TargetContainer to JSON format and writes it to the history|

# Public Static Methods

### AddTarget
`void AddTarget(Target mTarget)`  
If the history already contains a [[Target|Target]] with the same name as mTarget (case sensitive), delete the [[Target|Target]] in the history, then add mTarget to the history.    
This way the TargetText will be updated in case it changed and the most recently scanned [[Target|Target]] is always at the end of the List.

|Parameters||
|---|---|
|mTarget|[[Target|Target]]: the Target you want to add to the history|

### ClearHistory
`void ClearHistory()`  
Writes a JSON representation to the targetHistory.json file that is equal to a [[TargetContainer|TargetContainer]] that contains an empty list in targets. Basically resetting the history, so it's empty again.

### DeleteTarget
`void DeleteTarget(string targetName)`  
If a [[Target|Target]] with targetName as its name exists in the history, delete that entry and update the history.

|Parameters||
|---|---|
|targetName|string: the name of the Target you want to delete|

### Exists
`bool Exists(string targetName)`  
Loops through the List of [[Targets|Target]] in the current history and returns true if the name of a [[Target|Target]] matches with targetName (case sensitive), else return false.

|Parameters||
|---|---|
|targetName|string: the name of the Target you|

|Returns||
|---|---|
|bool|return true if a Target with targetName as its name exists in the current version of the history, else return false|

### GetHistoryPath
`string GetHistoryPath()`  
returns the path where the targetHistory.json file is stored. File gets created if it doesn't exist yet.

|Returns||
|---|---|
|string|filepath to targetHistory.json|

### GetLastTarget
`Target GetLastTarget()`  
Returns the last item of the history, which is always the most recently scanned [[Target|Target]]. If the history is empty, return null

|Returns||
|---|---|
|[[Target|Target]]| the most recently scanned Target|

### GetTarget
`Target GetTarget(string targetName)`  
Get a List with all [[Targets|Target]] of the history, then loop through the List to find a [[Target|Target]] with targetName as its name (case sensitive).  
if such a [[Target|Target]] exists, return it, else, return null.

|Parameters||
|---|---|
|targetName|string: the name of the Target you are looking for|

|Returns||
|---|---|
|[[Target|Target]]|the Target in the history that has targetName as its name or null if there is no Target with such name|

### GetTargetContainer
`TargetContainer GetTargetContainer()`  
Takes the content in the targetHistory.json file and converts it to a [[TargetContainer|TargetContainer]] using Unity's [JsonUtility.FromJson](https://docs.unity3d.com/ScriptReference/JsonUtility.FromJson.html).

|Returns||
|---|---|
|[[TargetContainer|TargetContainer]]|an up to date version of the current history|

### GetTargetList
`List<Target> GetTargetList()`  
Returns a List with all [[Targets|Target]] that are currently stored in the targetHistory.json file.

|Returns||
|---|---|
|List<Target>|a List with all Target in the history|

### ReadFromHistory
`string ReadFromHistory()`  
returns the whole text of the targetHistory.json file.

|Returns||
|---|---|
|string|containing all lines of the file|


### WriteToHistory
`void WriteToHistory(TargetContainer tc)`  
Generate a JSON representation of the public fields of a [[TargetContainer|TargetContainer]] using Unity's [JsonUtility.ToJson](https://docs.unity3d.com/ScriptReference/JsonUtility.ToJson.html) and then writes the result to the targetHistory.json file.

|Parameters||
|---|---|
|tc|[[TargetContainer|TargetContainer]]: the TargetContainer you want to convert to JSON|

---

[<div align="right">Go To: Prefabs](https://github.com/derElias/udvide-Client/wiki/Prefabs)