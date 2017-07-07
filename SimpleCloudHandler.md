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
||[void]()|[Start](#start)|Calls RegisteEventHandler|
||[void]()|[Update](#update)|Call [MoveToCenter](#movetocenter) and [CheckInternetConnection](#checkinternetconnection)|
|public|[void]()|[OnInitialized](#oninitialized)|Write a Log|
|public|[void]()|[OnInitError](#oniniterror)|Write a Log|
|public|[void]()|[OnUpdateError](#onupdateerror)|Write a Log|
|public|[void]()|[OnStateChanged](#onstatechanged)|Receives [mIsScanning](#mIsScanning)|
|public|[void]()|[OnNewSearchResult](#onnewsearchresult)|Calls the [Text](#Text) Destroyer, [GetTextFromWWW](#GetTextFromWWW) and change [mtargetmetadata](#mtargetmetadata)|
||[IEnumerator]()|[GetTextFromWWW](#gettextfromwww)|Coroutine receives the [targetName](#targetname),[url](#url),[ip](#ip)|
||[void]()|[MoveToCenter](#movetocenter)|receives [go](#go)|

## Methods

### Start
`void Start()`   

Defines [mCloudRecoBehaviour](#mcloudrecobehaviour) and calls [RegisterEventHandler](https://library.vuforia.com/sites/default/api/unity/classVuforia_1_1VirtualButtonAbstractBehaviour.html#a9ed93c62c3b0e6d57f1ee7e83dbaa787)   

### Update   
`void Update()`   

Calls every Frame [MoveToCenter](#movetocenter) and looks after the internet reachability.

### OnInitialized
`public void OnInitialized()`   

Shows if the Cloud Reco is initialized.


### OnInitError
`public void OnInitError(TargetFinder.InitState initError)`   

Shows if there are any initialize errors.

### OnUpdateError
`public void OnUpdateError(TargetFinder.UpdateState updateError)`   

Shows if there are any update errors.

### OnStateChanged
`public void OnStateChanged(bool scanning)`   

Set [mIsScanning](#misscanning) to true if the app is scanning


### OnNewSearchResult
`public void OnNewSearchResult(TargetFinder.TargetSearchResult targetSearchResult)`   

Calls the [Text](#text) Destroyer, [GetTextFromWWW](#gettextfromwww) and change [mTargetMetadata](#mtargetmetadata)

### CheckInternetConnection()
`public void CheckInternetConnection()`
Checks if the device is connected to the internet, if not, inform the user through statusUpdate

### MoveToCenter
`void MoveToCenter(GameObject go)`   

Sets the [Text](#text) in the middle of the Target.

## Coroutine

### GetTextFromWWW

Coroutine downloading the text from an url and setting the `Text.text` to `www.text`

`GetTextFromWWW(String targetName, string url)`

|Parameters||
|---|---|
|targetName|string: the [targetName](#targetName)|
|url|string: the [url](#url) where the Target Informations are saved|

---

[<div align="right">Go To: DeleteButton](https://github.com/derElias/udvide-Client/wiki/DeleteButton)