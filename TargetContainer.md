[<div align="left">Go To: Target](https://github.com/derElias/udvide-Client/wiki/Target)

---

# TargetContainer

`public class TargetContainer`  
This class is used for the [[Target History|TargetHistory]] and allows to store a List of [[Target|Target]]. The class is Serializable and its fields are public so [JsonUtility](https://docs.unity3d.com/ScriptReference/JsonUtility.html) works with it.

# Public Fields  

### targets

`public List<Target> targets`  
A list of [[Targets|Target]], which will be used by the History

# Public Constructor  

### TargetContainer

`public TargetContainer(List<Target> targets)`

|Parameters||
|---|---|
|targets|List<[[Target|Target]]>: the list of Targets for this TargetContainer|

# Public Methods

### GetTargets  

`public List<Target> GetTargets()`  
Simple getter method. Returns [targets](#targets)

|Returns||
|---|---|
|List<[[Target|Target]]>|the list of Targets saved in [targets](#targets)|

---

[<div align="right">Go To: TargetHistory](https://github.com/derElias/udvide-Client/wiki/TargetHistory)