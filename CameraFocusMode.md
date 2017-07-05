[<div align="left">Back To: AR Scene](https://github.com/derElias/udvide-Client/wiki/AR-Scene)

---

# CameraFocusMode

`public class CameraFocusMode`

Scanning a Target is sometimes blurry or not focused. This class is setting up the used FocusMode.
Using the `FOCUS_MODE_CONTINOUSAUTO` was the best way. In order to use something else follow the [different Focus Modes](https://library.vuforia.com/sites/default/api/unity/classVuforia_1_1CameraDevice.html#a9b3f89e32897a76acebd03a5bebb722c)  
Component of [[ARCamera|AR Scene#arcamera]]  
[Sourcecode]()

# Methods

### OnVuforiaStarted

`void OnVuforiaStarted()`
If vuforia is getting started, the `CameraDevice.FocusMode` ist changing to the selected FocusMode.


### OnPaused

`void OnPaused(bool paused)`
If vuforia is getting paused and started again, the `CameraDevice.FocusMode` ist changing to the selected FocusMode.


---

[<div align="right">Go To: EnableDisableMenu](https://github.com/derElias/udvide-Client/wiki/EnableDisableMenu)