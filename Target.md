[<div align="left">Go To: SimpleObjectPool](https://github.com/derElias/udvide-Client/wiki/SimpleObjectPool)

---

# Target

`public class Target`  
A Target consist of a name and a text. The text is what gets displayed when the Target is scanned. The class is Serializable and its fields are public so [JsonUtility](https://docs.unity3d.com/ScriptReference/JsonUtility.html) works with it and is also used for the [[Target History|TargetHistory]].

# Public Fields  

### name

`string name`  
The name of the Target  

### text

`string text`  
The text that gets displayed when scanning the Target

# Public Constructor  

### Target

`Target(string name, string text)`

|Parameters||
|---|---|
|name|string: the [name](#name) of the Target|
|text|string: the [text](#text) that the Target can display|

# Public Methods

### GetTargets  

`string GetName()`  
Simple getter method. Returns [name](#name).

|Returns||
|---|---|
|string|the [name](#name) of the Target object|

### GetText  

`string GetText()`  
Simple getter method. Returns [text](#text).

|Returns||
|---|---|
|string|the [text](#text) of the Target object|

### SetText  

`void SetText(string text)`  
Simple setter method. Sets the value of [text](#text).

|Parameters||
|---|---|
|text|string: the string you want to put into [text](#text)|

---

[<div align="right">Go To: TargetContainer](https://github.com/derElias/udvide-Client/wiki/TargetContainer)