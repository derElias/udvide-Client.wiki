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
        * Viewport
          * [Content](#content)
        * Scrollbar Horizontal
          * Sliding Area
            * Handle
        * Scrollbar Vertical
          * Sliding Area
            * Handle
    * [History Scroll View](#history-scroll-view)
      * Viewport
        * [HistoryText](#historytext)
      * Scrollbar Horizontal
        * Sliding Areaa
          * Handle
      * Scrollbar Vertical
        * Sliding Area
          * Handle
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

Prefab provided by the Vuforia Framework to handle the Camera Behaivour

**Udvide Components:** [CameraFocusMode](https://github.com/derElias/udvide-Client/wiki/CameraFocusMode)  
**Active:** true   
**Parent:** none  
**Children:** [Camera](#camera)  

## Camera

Unity Scene Object 

**Udvide Components:**  
**Active:** true  
**Parent:** [ARCamera](#arcamera)  
**Children:** [BackgroundPlane](#backgroundplane)  

## BackgroundPlane

A Plane used for the UI Design

**Udvide Components:**  
**Active:** true  
**Parent:** [Camera](#camera)  
**Children:** none  

## Canvas

Contains the UI content

**Udvide Components:** [[FlashlightButton|FlashlightButton]], [[Link|Link]]  
**Active:** true  
**Parent:** none  
**Children:** [MenuPanel](#menupanel), [HistoryPanel](#historypanel), [MenuBar](#menubar), [Flashlight](#flashlight), [History](#history), [EnableDisableMenu](#enabledisablemenu), [Menu](#menu), [EnableDisableHistory](#enabledisablehistory), [StatusUpdate](#statusupdate)  

## MenuPanel

The Menu Panel

**Udvide Components:**  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** [FHWS](#fhws), [Facebook](#facebook)  

## FHWS

A Hyperlink Button to the fhws.de

**Udvide Components:**  
**Active:** true  
**Parent:** [MenuPanel](#menupanel)  
**Children:** none  

## Facebook

A Hyperlink Button to the fhws facebook page

**Udvide Components:**  
**Active:** true  
**Parent:** [MenuPanel](#menupanel)  
**Children:** none  

## HistoryPanel

The menu for the History

**Udvide Components:**  
**Active:** false  
**Parent:** [Canvas](#canvas)  
**Children:** [ButtonPanel](#buttonpanel), [History Scroll View](#history-scroll-view), [DeleteHandler](#deletehandler), [DeleteConfirmWindow](#deleteconfirmwindow)  

## ButtonPanel

The Panel at the bottom of the history menu that contains the buttons to load the text of a specific target

**Udvide Components:**  
**Active:** true  
**Parent:** [HistoryPanel](#historypanel)  
**Children:** [Scroll View](#scroll-view)  

## Scroll View

GameObject that allows scrolling though the button panel

**Udvide Components:**  
**Active:** true  
**Parent:** [ButtonPanel](#buttonpanel)  
**Children:** Viewport, Scrollbar Horizontal, Scrollbar Vertical  

## Content

This contains the scrollable content in the button panel. For each Target in the targetHistory.json file a [[LoadContentButton|Prefabs#loadcontentbutton]] gets created as a child of Content

**Udvide Components:** [[HistoryScrollList|HistoryScrollList]]  
**Active:** true  
**Parent:** Viewport  
**Children:** none  

## History Scroll View

The scroll view allows scrolling through the history text

**Udvide Components:**  
**Active:** true  
**Parent:** none  
**Children:** Viewport, Scrollbar Horizontal, Scrollbar Vertical  

## HistoryText

The textfield in the history menu that displays the text of a target

**Udvide Components:**  
**Active:** true  
**Parent:** Viewport    
**Children:** none  

## DeleteHandler

This object contains the script for deleting a [[Target|Target]] from the history

**Udvide Components:** [[DeleteHandler|DeleteHandler]]  
**Active:** true  
**Parent:** [HistoryPanel](#historypanel)  
**Children:** none    

## DeleteConfirmWindow

The Window that pops up, when you click on the DeleteButton

**Udvide Components:**  
**Active:** false  
**Parent:** [HistoryPanel](#historypanel)  
**Children:** [Message](#message), [DeleteYesButton](#deleteyesbutton), [DeleteNoButton](#deletenobutton)    

## Message

The message that appears on the [DeleteConfirmWindow](#deleteconfirmwindow)

**Udvide Components:**  
**Active:** true  
**Parent:** [DeleteConfirmWindow](#deleteconfirmwindow)    
**Children:** none  

## DeleteYesButton

The button on the [DeleteConfirmWindow](#deleteconfirmwindow), that eventually deletes a target from the history

**Udvide Components:**  
**Active:** true  
**Parent:** [DeleteConfirmWindow](#deleteconfirmwindow)    
**Children:** [YesText](#yestext)  

## YesText

The text on the [DeleteYesButton](#deleteyesbutton), simply saying "Yes"

**Udvide Components:**  
**Active:** true  
**Parent:** [DeleteYesButton](#deleteyesbutton)    
**Children:** none  

## DeleteNoButton

The button on the [DeleteConfirmWindow](#deleteconfirmwindow), that closes the window 

**Udvide Components:**  
**Active:** true  
**Parent:** [DeleteConfirmWindow](#deleteconfirmwindow)    
**Children:** [NoText](#notext)  

## NoText

While it is called "NoText", this is indeed a text that appears on the [DeleteNoButton](#deletenobutton) and simply says "No"

**Udvide Components:**  
**Active:** true  
**Parent:** [DeleteNoButton](#deletenobutton)    
**Children:** none  

## MenuBar

A Bar used for the UI Design

**Udvide Components:**  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** none  

## Flashlight

The Button to toggle the Flashlight

**Udvide Components:**  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** none  

## History

The Button the bring up the history menu

**Udvide Components:**  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** none  

## EnableDisableMenu

This handles the enable disable menu behaivour

**Udvide Components:** [[EnableDisableMenu|EnableDisableMenu]]  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** none  

## Menu

The button to bring up the menu

**Udvide Components:**  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** none  

## EnableDisableHistory

This handles the enable disable history behaivour

**Udvide Components:** [[EnableDisableMenu|EnableDisableMenu]]  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** none  

## StatusUpdate

A textbox that is right now only used to tell the user when he has no internet connection

**Udvide Components:**  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** none  

## EventSystem

Gets autocreated when you create a UI element.  
Handles input, raycasting, and sending events

**Udvide Components:**  
**Active:** true  
**Parent:** none  
**Children:** none  

## CloudRecognition

Prefab provided by the Vuforia Framework to set up the CloudRecognition 

**Udvide Components:** [[SimpleCloudHandler|SimpleCloudHandler]]  
**Active:** true  
**Parent:** none  
**Children:** [ImageTarget](#imagetarget)  

## ImageTarget

Shows the camera where to bring up the AR object

**Udvide Components:**  
**Active:** true  
**Parent:** [CloudRecognition](#cloudrecognition)    
**Children:** none  

## LastTarget

GameObject that loads the text of the most recently scannend target into [HistoryText](#historytext) 

**Udvide Components:** [[ImportLastTarget|ImportLastTarget]]  
**Active:** true  
**Parent:** none  
**Children:** none  

## ButtonObjectPool

used for the creation/deletion of the [[LoadContentButtons|Prefabs#loadcontentbutton]] under [Content](#content)

**Udvide Components:** [[SimpleObjectPool|SimpleObjectPool]]  
**Active:** true  
**Parent:** none  
**Children:** none  

## LeanTouch

This is handling the touch controls

**Udvide Components:**  
**Active:** true  
**Parent:** none  
**Children:** none  

---
[<div align="right">Go To: CameraFocusMode](https://github.com/derElias/udvide-Client/wiki/CameraFocusMode)