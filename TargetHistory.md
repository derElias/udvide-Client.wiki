**WIP**


//This class covers methodes for the targetHistory.json file  
public static class TargetHistory  

|public static functions||
|---|---|
|`string GetHistoryPath()`|//returns the path where the targetHistory.json file is stored<br/>//file gets created if it doesn't exist yet|
|`string ReadFromHistory()`|//returns the whole text of the targetHistory.json file|
|`void WriteToHistory(TargetContainer tc)`||
|`void ClearHistory()`||
|`TargetContainer GetTargetContainer()`|//returns an Object of MarkerContainer, containing all the targets in the current targetHistory.json file|
|`void AddTarget(string targetName, string targetText)`|//Deletes the previous Target with the same name if it exists and then adds the Target to the History  <br/>//This way the TargetText will be updated in case it changed and the most recently scanned Target is always at the end of the List|
|`List<Target> GetTargetList()`|//Returns a List with all Targets that are currently stored in the targetHistory.json file|
|`Target GetTarget(string targetName)`|//searches for a Target in the targetHistory.json file that has the same name as targetName  <br>//if such a Target exists, return it|
|`bool Exists(string targetName)`|//returns true if a Target with targetName already exists|
|`Target GetLastTarget()`|//returns the most recently scanned Target|
|`void DeleteTarget(string targetName)`||
  