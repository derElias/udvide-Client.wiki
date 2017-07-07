[<div align="left">Back To: FlashlightButton](https://github.com/derElias/udvide-Client/wiki/FlashlightButton)   

---

# SimpleCloudHandler   
`public class SimpleCloudHandler`

SimpleCloudHandler is a by Vuforia defined class, to allow handling the Cloud Recognition.  
Component of [[CloudRecognition|AR Scene#cloudrecognition]]  
[Sourcecode]()
# Summary   

## Fields   

|Access|Type|Name|Comment|
|---|---|---|---|
|private|[CloudRecoBehaviour](https://library.vuforia.com/sites/default/api/unity/classVuforia_1_1CloudRecoAbstractBehaviour.html)|[mCloudRecoBehaviour](#mCloudRecoBehaviour)|Instatiate the CloudRecoBehaviour Class |
|private|[ObjectTracker](https://library.vuforia.com/sites/default/api/unity/classVuforia_1_1ObjectTracker.html)|[mImageTracker](#mImageTracker)|Instantiate the ObjectTracker Class |
|private|[bool]()|[mIsScanning](#mIsScanning)|Variable used to show Vuforias scanning State|
|private|[static string]()|[mTargetMetadata](#mTargetMetadata)|Shows targets Metadata|
|public|[ImageTargetBehaviour](https://library.vuforia.com/sites/default/api/unity/classVuforia_1_1ImageTargetAbstractBehaviour.html)|[ImageTargetTemplate](#ImageTargetTemplate)|Instantiate the ImageTargetBehaivour Class|
|public|[GameObject]()|[Text](#Text)|Create a GameObject named Text|
|public|[GameObject]()|[mBundleInstance](#mBundleInstance)||
|public|[GameObject]()|[HistoryText](#HistoryText)|Create a GameObject named HistoryText|
|public|[string]()|[ip](#ip)|Receives the server ip|
|public|[TextMeshProUGUI]()|[statusUpdate](#statusUpdate)|Receives the network status|

## Methods

|Access|Type|Method|Comment|
|---|---|---|---|
||[void]()|[Start](#Start)|Calls RegisteEventHandler|
||[void]()|[Update](#Update)|Call [MoveToCenter](#MoveToCenter) and update of [statusUpdate](#statusUpdate)|
|public|[void]()|[OnInitialized](#OnInitialized)|Write a Log|
|public|[void]()|[OnInitError](#OnInitError)|Write a Log|
|public|[void]()|[OnUpdateError](#OnUpdateError)|Write a Log|
|public|[void]()|[OnStateChanged](#OnStateChanged)|Receives [mIsScanning](#mIsScanning)|
|public|[void]()|[ChangeScannState](#ChangeScannState)|Changes the [mCloudRecoBehaviour](#mCloudRecoBehaviour)|
|public|[void]()|[OnNewSearchResult](#OnNewSearchResult)|Calls the [Text](#Text) Destroyer, [GetTextFromWWW](#GetTextFromWWW) and change [mTargetMetadata](#mTargetMetadata)|
||[IEnumerator]()|[GetTextFromWWW](#GetTextFromWWW)|Coroutine receives the [targetName](#targetName),[url](#url),[ip](#ip)|
||[void]()|[MoveToCenter](#MoveToCenter)|receives [go](#go)|

### mCloudRecoBehaviour   
### mImageTracker   
### mIsScanning   
### mTargetMetadata   
### ImageTargetTemplate   
### mBundleInstance


### ip   

`string ip`   




### Text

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