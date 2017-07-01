# * WIP * WIP * WIP * WIP * WIP * WIP * WIP * WIP * WIP * WIP * WIP *

# TargetHistory

`public static class TargetHistory`  
This class covers methodes for the Target History. The History is a JSON File called "targetHistory.json" that gets saved on the external storage of your device. The JSON file contains a TargetContainer, which contains a list of Targets.  

# Summary

|public static methodes||
|---|---|
|[string GetHistoryPath()](#gethistorypath)|Returns the storage path the targetHistory.json file|
|[string ReadFromHistory()](#readfromhistory)|Returns the whole text of the targetHistory.json file|
|[void WriteToHistory(TargetContainer tc)](#writetohistory)|Converts a TargetContainer to JSON format and writes it to the History|
|[void ClearHistory()](#clearhistory)|Resets the History to an empty list|
|[TargetContainer GetTargetContainer()](#gettargetcontainer)|Returns an Object of MarkerContainer that contains all Targets in the current targetHistory.json file|
|[void AddTarget(string targetName, string targetText)](#addtarget)|Deletes the previous Target with the same name if it exists and then adds the new Target to the History|
|[List<Target> GetTargetList()](#gettargetlist)|Returns a List with all Targets that are currently stored in the targetHistory.json file|
|[Target GetTarget(string targetName)](#gettarget)|Searches for a Target in the targetHistory.json file that has the same name as targetName <br>if such a Target exists, return it|
|[bool Exists(string targetName)](#exists)|Returns true if a Target with the same name already exists|
|[Target GetLastTarget()](#getlasttarget)|Returns the most recently scanned Target|
|[void DeleteTarget(string targetName)](#deletetarget)|Deletes the Target from the history|

# Public Static Methodes

### GetHistoryPath
`string GetHistoryPath()`  
returns the path where the targetHistory.json file is stored. File gets created if it doesn't exist yet

|Returns||
|---|---|
|string|filepath to targetHistory.json|

### ReadFromHistory
`string ReadFromHistory()`  
returns the whole text of the targetHistory.json file

|Returns||
|---|---|
|string|containing all lines of the file|


### WriteToHistory
`void WriteToHistory(TargetContainer tc)`  
Generate a JSON representation of the public fields of a [TargetContainer]() using Unity's [JsonUtility.ToJson](https://docs.unity3d.com/ScriptReference/JsonUtility.ToJson.html) and then writes the result to the targetHistory.json file

|Parameters||
|---|---|
|tc|[TargetContainer](): the TargetContainer you want to convert to JSON|

### ClearHistory
`void ClearHistory()`  
Writes a JSON representation of a [TargetContainer](), containing an empty list in targets, to the targetHistory.json file. Basically resetting the History, so it's empty again.

### GetTargetContainer
`TargetContainer GetTargetContainer()`  
Takes the content in the targetHistory.json file and converts it to a [TargetContainer]() using Unity's [JsonUtility.FromJson](https://docs.unity3d.com/ScriptReference/JsonUtility.FromJson.html)

|Returns||
|---|---|
|[TargetContainer]()|an up to date version of the current history|

### AddTarget
`void AddTarget(string targetName, string targetText)`  
Deletes the previous Target with the same name if it exists and then adds the Target to the History  <br/>This way the TargetText will be updated in case it changed and the most recently scanned Target is always at the end of the List

|Parameters||
|---|---|
|||

### GetTargetList
`List<Target> GetTargetList()`  
Returns a List with all Targets that are currently stored in the targetHistory.json file

|Returns||
|---|---|
|||

### GetTarget
`Target GetTarget(string targetName)`  
searches for a Target in the targetHistory.json file that has the same name as targetName  <br>if such a Target exists, return it

|Parameters||
|---|---|
|||

|Returns||
|---|---|
|||

### Exists
`bool Exists(string targetName)`  
returns true if a Target with targetName already exists

|Parameters||
|---|---|
|||

|Returns||
|---|---|
|||

### GetLastTarget
`Target GetLastTarget()`  
returns the most recently scanned Target

|Returns||
|---|---|
|||

### DeleteTarget
`void DeleteTarget(string targetName)`  

|Parameters||
|---|---|
|||
