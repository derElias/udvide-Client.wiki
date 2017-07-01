# Target

`public class Target`  
This class ... and is used for the [[Target History|TargetHistory]]. The class is Serializable and its fields are public so [JsonUtility](https://docs.unity3d.com/ScriptReference/JsonUtility.html) works with it.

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
|name|string: |
|text|string: |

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