[<div align="left">Back To: Assets](https://github.com/derElias/udvide-Client/wiki/Assets)

---

# AR Scene

The AR Scene is the only scene that is used in Udvide and provides everthing that is needed

# Object Hirarchy

The GameObject hirarchy of the scene

* [ARCamera](#arcamera)
  * [Camera](#camera)
    * [BackgroundPlane](#backgroundplane)
* [Canvas](#canvas)
  * [MenuPanel](#menupanel)
    * [FHWS](#fhws)
    * [Facebook](#facebook)
  * [HistoryPanel](#historypanel)
    * [ButtonPanel](#buttonpanel)
      * [Scroll View](#scroll-view)
        * [Viewport](#viewport)
          * [Content](#content)
        * [Scrollbar Horizontal](#scrollbar-horizontal)
          * [Sliding Area](#sliding-area)
            * [Handle](#handle)
        * [Scrollbar Vertical](#scrollbar-vertical)
          * [Sliding Area](#sliding-area)
            * [Handle](#handle)
    * [History Scroll View](#history-scroll-view)
      * [Viewport](#viewport)
        * [HistoryText](#historytext)
      * [Scrollbar Horizontal](#scrollbar-horizontal)
        * [Sliding Area](#sliding-area)
          * [Handle](#handle)
      * [Scrollbar Vertical](#scrollbar-vertical)
        * [Sliding Area](#sliding-area)
          * [Handle](#handle)
    * [DeleteHandler](#deletehandler)
    * [DeleteConfirmWindow](#deleteconfirmwindow)
      * [Message](#message)
      * [DeleteYesButton](#deleteyesbutton)
        * [YesText](#yestext)
      * [DeleteNoButton](#deletenobutton)
        * [NoText](#notext)
  * [MenuBar](#menubar)
  * [Flashlight](#flashlight)
  * [History](#history)
  * [EnableDisableMenu](#enabledisablemenu)
  * [Menu](#menu)
  * [EnableDisableHistory](#enabledisablehistory)
  * [StatusUpdate](#statusupdate)
* [EventSystem](#eventsystem)
* [CloudRecognition](#cloudrecognition)
  * [ImageTarget](#imagetarget)
* [LastTarget](#lasttarget)
* [ButtonObjectPool](#buttonobjectpool)
* [LeanTouch](#leantouch)

## ARCamera

Prefab provided by the Vuforia Framework to ...

**Relevant Components:** [CameraFocusMode](https://github.com/derElias/udvide-Client/wiki/CameraFocusMode)  
**Active:** true   
**Parent:** none  
**Children:** [Camera](#camera)  

## Camera

**Relevant Components:**  
**Active:** true  
**Parent:** [ARCamera](#arcamera)  
**Children:** [BackgroundPlane](#backgroundplane)  

## BackgroundPlane

**Relevant Components:**  
**Active:** true  
**Parent:** [Camera](#camera)  
**Children:** none  

## Canvas

**Relevant Components:** [[FlashlightButton|FlashlightButton]], [[Link|Link]]  
**Active:** true  
**Parent:** none  
**Children:** [MenuPanel](#menupanel), [HistoryPanel](#historypanel), [MenuBar](#menubar), [Flashlight](#flashlight), [History](#history), [EnableDisableMenu](#enabledisablemenu), [Menu](#menu), [EnableDisableHistory](#enabledisablehistory), [StatusUpdate](#statusupdate)  

## MenuPanel

**Relevant Components:**  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** [FHWS](#fhws), [Facebook](#facebook)  

## FHWS

**Relevant Components:**  
**Active:** true  
**Parent:** [MenuPanel](#menupanel)  
**Children:** none  

## Facebook

**Relevant Components:**  
**Active:** true  
**Parent:** [MenuPanel](#menupanel)  
**Children:** none  

## HistoryPanel

The menu for the History

**Relevant Components:**  
**Active:** false  
**Parent:** [Canvas](#canvas)  
**Children:** [ButtonPanel](#buttonpanel), [History Scroll View](#history-scroll-view), [DeleteHandler](#deletehandler), [DeleteConfirmWindow](#deleteconfirmwindow)  

## ButtonPanel

The Panel at the bottom of the history menu that contains all buttons

**Relevant Components:**  
**Active:** true  
**Parent:** [HistoryPanel](#historypanel)  
**Children:** [Scroll View](#scroll-view)  

## Scroll View

**Relevant Components:**  
**Active:** true  
**Parent:** [ButtonPanel](#buttonpanel)  
**Children:** [Viewport](#viewport), [Scrollbar Horizontal](#scrollbar-horizontal), [Scrollbar Vertical](#scrollbar-vertical)  

## Viewport

**Relevant Components:**  
**Active:** true  
**Parent:** [Scroll View](#scroll-view)  
**Children:** [Content](#content)  

## Content

For each Target in the targetHistory.json file a [[LoadContentButton|Prefabs#loadcontentbutton]] gets created as a child of Content

**Relevant Components:** [[HistoryScrollList|HistoryScrollList]]  
**Active:** true  
**Parent:** [Viewport](#viewport)  
**Children:** none  

## Scrollbar Horizontal

**Relevant Components:**  
**Active:** true  
**Parent:** [Scroll View](#scroll-view)  
**Children:** [Sliding Area](#sliding-area)  

## Sliding Area

**Relevant Components:**  
**Active:** true  
**Parent:** [Scrollbar Horizontal](#scrollbar-horizontal)  
**Children:** none  

## Handle

**Relevant Components:**  
**Active:** true  
**Parent:** [Sliding Area](#sliding-area)  
**Children:** none  

## Scrollbar Verical

**Relevant Components:**  
**Active:** true  
**Parent:** [Scroll View](#scroll-view)  
**Children:** [Sliding Area](#sliding-area)  

## Sliding Area

**Relevant Components:**  
**Active:** true  
**Parent:** [Scrollbar Vertical](#scrollbar-vertical)  
**Children:** [Handle](#handle)  

## Handle

**Relevant Components:**  
**Active:** true  
**Parent:** [Sliding Area](#sliding-area)  
**Children:** none  

## History Scroll View

**Relevant Components:**  
**Active:** true  
**Parent:** none  
**Children:** [Viewport](#viewport), [Scrollbar Horizontal](#scrollbar-horizontal), [Scrollbar Vertical](#scrollbar-vertical)  

## Viewport

**Relevant Components:**  
**Active:** true  
**Parent:** [History Scroll View](#history-scroll-view)    
**Children:** [HistoryText](#historytext)    

## HistoryText

The textfield in the history menu that displays the text of a target

**Relevant Components:**  
**Active:** true  
**Parent:** [Viewport](#viewport)    
**Children:** none  

## Scrollbar Horizontal

**Relevant Components:**  
**Active:** true  
**Parent:** [History Scroll View](#history-scroll-view)    
**Children:** [Sliding Area](#sliding-area)  

## Sliding Area

**Relevant Components:**  
**Active:** true  
**Parent:** [Scrollbar Horizontal](#scrollbar-horizontal)  
**Children:** [Handle](#handle)  

## Handle

**Relevant Components:**  
**Active:** true  
**Parent:** [Sliding Area](#sliding-area)  
**Children:** none  

## Scrollbar Vertical

**Relevant Components:**  
**Active:** true  
**Parent:** [History Scroll View](#history-scroll-view)    
**Children:** [Sliding Area](#sliding-area)  

## Sliding Area

**Relevant Components:**  
**Active:** true  
**Parent:** [Scrollbar Vertical](#scrollbar-vertical)  
**Children:** [Handle](#handle)  

## Handle

**Relevant Components:**  
**Active:** true  
**Parent:** [Sliding Area](#sliding-area)  
**Children:** none  

## DeleteHandler

**Relevant Components:** [[DeleteHandler|DeleteHandler]]  
**Active:** true  
**Parent:** [HistoryPanel](#historypanel)  
**Children:** none    

## DeleteConfirmWindow

The Window that pops up, when you click on the DeleteButton

**Relevant Components:**  
**Active:** false  
**Parent:** [HistoryPanel](#historypanel)  
**Children:** [Message](#message), [DeleteYesButton](#deleteyesbutton), [DeleteNoButton](#deletenobutton)    

## Message

The message that appears on the [DeleteConfirmWindow](#deleteconfirmwindow)

**Relevant Components:**  
**Active:** true  
**Parent:** [DeleteConfirmWindow](#deleteconfirmwindow)    
**Children:** none  

## DeleteYesButton

The button on the [DeleteConfirmWindow](#deleteconfirmwindow), that eventually deletes a target from the history

**Relevant Components:**  
**Active:** true  
**Parent:** [DeleteConfirmWindow](#deleteconfirmwindow)    
**Children:** [YesText](#yestext)  

## YesText

The text on the [DeleteYesButton](#deleteyesbutton), simply saying "Yes"

**Relevant Components:**  
**Active:** true  
**Parent:** [DeleteYesButton](#deleteyesbutton)    
**Children:** none  

## DeleteNoButton

The button on the [DeleteConfirmWindow](#deleteconfirmwindow), that closes the window 

**Relevant Components:**  
**Active:** true  
**Parent:** [DeleteConfirmWindow](#deleteconfirmwindow)    
**Children:** [NoText](#notext)  

## NoText

While it is called "NoText", this is indeed a text that appears on the [DeleteNoButton](#deletenobutton) and simply says "No"

**Relevant Components:**  
**Active:** true  
**Parent:** [DeleteNoButton](#deletenobutton)    
**Children:** none  

## MenuBar

**Relevant Components:**  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** none  

## Flashlight

**Relevant Components:**  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** none  

## History

**Relevant Components:**  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** none  

## EnableDisableMenu

**Relevant Components:** [[EnableDisableMenu|EnableDisableMenu]]  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** none  

## Menu

**Relevant Components:**  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** none  

## EnableDisableHistory

**Relevant Components:** [[EnableDisableMenu|EnableDisableMenu]]  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** none  

## StatusUpdate

A textbox that is right now only used to tell the user when he has no internet connection

**Relevant Components:**  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** none  

## EventSystem

**Relevant Components:**  
**Active:** true  
**Parent:** none  
**Children:** none  

## CloudRecognition

Prefab provided by the Vuforia Framework to ...

**Relevant Components:** [[SimpleCloudHandler|SimpleCloudHandler]]  
**Active:** true  
**Parent:** none  
**Children:** [ImageTarget](#imagetarget)  

## ImageTarget

**Relevant Components:**  
**Active:** true  
**Parent:** [CloudRecognition](#cloudrecognition)    
**Children:** none  

## LastTarget

**Relevant Components:** [[ImportLastTarget|ImportLastTarget]]  
**Active:** true  
**Parent:** none  
**Children:** none  

## ButtonObjectPool

**Relevant Components:** [[SimpleObjectPool|SimpleObjectPool]]  
**Active:** true  
**Parent:** none  
**Children:** none  

## LeanTouch

**Relevant Components:**  
**Active:** true  
**Parent:** none  
**Children:** none  

---
[<div align="right">Go To: CameraFocusMode](https://github.com/derElias/udvide-Client/wiki/CameraFocusMode)