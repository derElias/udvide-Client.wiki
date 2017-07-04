# AR Scene

//TODO, Problem: Objects with same name. Linking doesn't work

# Object Hirarchy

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

**Relevant Components:**  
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

**Relevant Components:**  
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

**Relevant Components:**  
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

**Relevant Components:**  
**Active:** true  
**Parent:** [HistoryPanel](#historypanel)  
**Children:** none    

## DeleteConfirmWindow

**Relevant Components:**  
**Active:** false  
**Parent:** [HistoryPanel](#historypanel)  
**Children:** [Message](#message), [DeleteYesButton](#deleteyesbutton), [DeleteNoButton](#deletenobutton)    

## Message

**Relevant Components:**  
**Active:** true  
**Parent:** [DeleteConfirmWindow](#deleteconfirmwindow)    
**Children:** none  

## DeleteYesButton

**Relevant Components:**  
**Active:** true  
**Parent:** [DeleteConfirmWindow](#deleteconfirmwindow)    
**Children:** [YesText](#yestext)  

## YesText

**Relevant Components:**  
**Active:** true  
**Parent:** [DeleteYesButton](#deleteyesbutton)    
**Children:** none  

## DeleteNoButton

**Relevant Components:**  
**Active:** true  
**Parent:** [DeleteConfirmWindow](#deleteconfirmwindow)    
**Children:** [NoText](#notext)  

## NoText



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

**Relevant Components:**  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** none  

## Menu

**Relevant Components:**  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** none  

## EnableDisableHistory

**Relevant Components:**  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** none  

## StatusUpdate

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

**Relevant Components:**  
**Active:** true  
**Parent:** none  
**Children:** [ImageTarget](#imagetarget)  

## ImageTarget

**Relevant Components:**  
**Active:** true  
**Parent:** [CloudRecognition](#cloudrecognition)    
**Children:** none  

## LastTarget

**Relevant Components:**  
**Active:** true  
**Parent:** none  
**Children:** none  

## ButtonObjectPool

**Relevant Components:**  
**Active:** true  
**Parent:** none  
**Children:** none  

## LeanTouch

**Relevant Components:**  
**Active:** true  
**Parent:** none  
**Children:** none  
