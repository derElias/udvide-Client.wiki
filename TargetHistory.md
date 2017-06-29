**WIP**


This class covers methodes for the targetHistory.json file  
public static class TargetHistory  

|public static functions||
|---|---|
|`string GetHistoryPath()`|Returns the path where the targetHistory.json file is stored|
|`string ReadFromHistory()`|Returns the whole text of the targetHistory.json file|
|`void WriteToHistory(TargetContainer tc)`||
|`void ClearHistory()`|Resets the History to an empty list|
|`TargetContainer GetTargetContainer()`|returns an Object of MarkerContainer that contains all Targets in the current targetHistory.json file|
|`void AddTarget(string targetName, string targetText)`|Deletes the previous Target with the same name if it exists and then adds the new Target to the History|
|`List<Target> GetTargetList()`|Returns a List with all Targets that are currently stored in the targetHistory.json file|
|`Target GetTarget(string targetName)`|Searches for a Target in the targetHistory.json file that has the same name as targetName <br>if such a Target exists, return it|
|`bool Exists(string targetName)`|returns true if a Target with the same name already exists|
|`Target GetLastTarget()`|returns the most recently scanned Target|
|`void DeleteTarget(string targetName)`|deletes the Target from the history|

# GetHistoryPath
`string GetHistoryPath()`
returns the path where the targetHistory.json file is stored<br/>file gets created if it doesn't exist yet|

# ReadFromHistory
`string ReadFromHistory()`
returns the whole text of the targetHistory.json file

# WriteToHistory
`void WriteToHistory(TargetContainer tc)`

# ClearHistory
`void ClearHistory()`

# GetTargetContainer
`TargetContainer GetTargetContainer()`
returns an Object of MarkerContainer, containing all the targets in the current targetHistory.json file

# AddTarget
`void AddTarget(string targetName, string targetText)`
Deletes the previous Target with the same name if it exists and then adds the Target to the History  <br/>This way the TargetText will be updated in case it changed and the most recently scanned Target is always at the end of the List

# GetTargetList
`List<Target> GetTargetList()`
Returns a List with all Targets that are currently stored in the targetHistory.json file

# GetTarget
`Target GetTarget(string targetName)`
searches for a Target in the targetHistory.json file that has the same name as targetName  <br>if such a Target exists, return it

# Exists
`bool Exists(string targetName)`
returns true if a Target with targetName already exists

# GetLastTarget
`Target GetLastTarget()`
returns the most recently scanned Target

# DeleteTarget
`void DeleteTarget(string targetName)`

