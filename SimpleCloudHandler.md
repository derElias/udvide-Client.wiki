[<div align="left">Back To: FlashlightButton](https://github.com/derElias/udvide-Client/wiki/FlashlightButton)   

---

# SimpleCloudHandler   
`public class SimpleCloudHandler`

SimpleCloudHandler is a by Vuforia defined class, to allow handling the Cloud Recognition.  
Component of [[CloudRecognition|AR Scene#cloudrecognition]]  
[Sourcecode]()

# Public Fields

## Text

`GameObject Text`

The used ImageTarget


### statusUpdate

`TextMeshProUGUI statusUpdate`

Status of the Internet Connection
 

# Coroutine

### GetTextFromWWW

Coroutine downloading the text from an url and setting the `Text.text` to `www.text`

`GetTextFromWWW(String targetName, string url)`

|Parameters||
|---|---|
|targetName|string: the [targetName](#targetName)|
|url|string: the [url](#url) where the Target Informations are saved|

---

[<div align="right">Go To: DeleteButton](https://github.com/derElias/udvide-Client/wiki/DeleteButton)