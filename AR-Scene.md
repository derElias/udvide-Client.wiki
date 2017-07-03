# AR Scene

//TODO, Problem: Objects with same name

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

**Components:**  
**Active:** true  
**Parent:** none  
**Children:** [Camera](#camera)  

## Camera

**Components:**  
**Active:** true  
**Parent:** [ARCamera](#arcamera)  
**Children:** [BackgroundPlane](#backgroundplane)  

## BackgroundPlane

**Components:**  
**Active:** true  
**Parent:** [Camera](#camera)  
**Children:** none  

## Canvas

**Components:**  
**Active:** true  
**Parent:** none  
**Children:** [MenuPanel](#menupanel), [HistoryPanel](#historypanel), [MenuBar](#menubar), [Flashlight](#flashlight), [History](#history), [EnableDisableMenu](#enabledisablemenu), [Menu](#menu), [EnableDisableHistory](#enabledisablehistory), [StatusUpdate](#statusupdate)  

## MenuPanel

**Components:**  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** [FHWS](#fhws), [Facebook](#facebook)  

## FHWS

**Components:**  
**Active:** true  
**Parent:** [MenuPanel](#menupanel)  
**Children:** none  

## Facebook

**Components:**  
**Active:** true  
**Parent:** [MenuPanel](#menupanel)  
**Children:** none  

## HistoryPanel

**Components:**  
**Active:** false  
**Parent:** [Canvas](#canvas)  
**Children:** [ButtonPanel](#buttonpanel), [History Scroll View](#history-scroll-view), [DeleteHandler](#deletehandler), [DeleteConfirmWindow](#deleteconfirmwindow)  

## ButtonPanel

**Components:**  
**Active:** true  
**Parent:** [HistoryPanel](#historypanel)  
**Children:** [Scroll View](#scroll-view)  

## Scroll View

**Components:**  
**Active:** true  
**Parent:** [ButtonPanel](#buttonpanel)  
**Children:** [Viewport](#viewport), [Scrollbar Horizontal](#scrollbar-horizontal), [Scrollbar Vertical](#scrollbar-vertical)  

## Viewport

**Components:**  
**Active:** true  
**Parent:** [Scroll View](#scroll-view)  
**Children:** [Content](#content)  

## Content

**Components:**  
**Active:** true  
**Parent:** [Viewport](#viewport)  
**Children:** none  

## Scrollbar Horizontal

**Components:**  
**Active:** true  
**Parent:** [Scroll View](#scroll-view)  
**Children:** [Sliding Area](#sliding-area)  

## Sliding Area

**Components:**  
**Active:** true  
**Parent:** [Scrollbar Horizontal](#scrollbar-horizontal)  
**Children:** none  

## Handle

**Components:**  
**Active:** true  
**Parent:** [Sliding Area](#sliding-area)  
**Children:** none  

## Scrollbar Verical

**Components:**  
**Active:** true  
**Parent:** [Scroll View](#scroll-view)  
**Children:** [Sliding Area](#sliding-area)  

## Sliding Area

**Components:**  
**Active:** true  
**Parent:** [Scrollbar Vertical](#scrollbar-vertical)  
**Children:** [Handle](#handle)  

## Handle

**Components:**  
**Active:** true  
**Parent:** [Sliding Area](#sliding-area)  
**Children:** none  

## History Scroll View

**Components:**  
**Active:** true  
**Parent:** none  
**Children:** [Viewport](#viewport), [Scrollbar Horizontal](#scrollbar-horizontal), [Scrollbar Vertical](#scrollbar-vertical)  

## Viewport

**Components:**  
**Active:** true  
**Parent:** [History Scroll View](#history-scroll-view)    
**Children:** [HistoryText](#historytext)    

## HistoryText

**Components:**  
**Active:** true  
**Parent:** [Viewport](#viewport)    
**Children:** none  

## Scrollbar Horizontal

**Components:**  
**Active:** true  
**Parent:** [History Scroll View](#history-scroll-view)    
**Children:** [Sliding Area](#sliding-area)  

## Sliding Area

**Components:**  
**Active:** true  
**Parent:** [Scrollbar Horizontal](#scrollbar-horizontal)  
**Children:** [Handle](#handle)  

## Handle

**Components:**  
**Active:** true  
**Parent:** [Sliding Area](#sliding-area)  
**Children:** none  

## Scrollbar Vertical

**Components:**  
**Active:** true  
**Parent:** [History Scroll View](#history-scroll-view)    
**Children:** [Sliding Area](#sliding-area)  

## Sliding Area

**Components:**  
**Active:** true  
**Parent:** [Scrollbar Vertical](#scrollbar-vertical)  
**Children:** [Handle](#handle)  

## Handle

**Components:**  
**Active:** true  
**Parent:** [Sliding Area](#sliding-area)  
**Children:** none  

## DeleteHandler

**Components:**  
**Active:** true  
**Parent:** [HistoryPanel](#historypanel)  
**Children:** none    

## DeleteConfirmWindow

**Components:**  
**Active:** false  
**Parent:** [HistoryPanel](#historypanel)  
**Children:** [Message](#message), [DeleteYesButton](#deleteyesbutton), [DeleteNoButton](#deletenobutton)    

## Message

**Components:**  
**Active:** true  
**Parent:** [DeleteConfirmWindow](#deleteconfirmwindow)    
**Children:** none  

## DeleteYesButton

**Components:**  
**Active:** true  
**Parent:** [DeleteConfirmWindow](#deleteconfirmwindow)    
**Children:** [YesText](#yestext)  

## YesText

**Components:**  
**Active:** true  
**Parent:** [DeleteYesButton](#deleteyesbutton)    
**Children:** none  

## DeleteNoButton

**Components:**  
**Active:** true  
**Parent:** [DeleteConfirmWindow](#deleteconfirmwindow)    
**Children:** [NoText](#notext)  

## NoText

**Components:**  
**Active:** true  
**Parent:** [DeleteNoButton](#deletenobutton)    
**Children:** none  

## MenuBar

**Components:**  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** none  

## Flashlight

**Components:**  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** none  

## History

**Components:**  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** none  

## EnableDisableMenu

**Components:**  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** none  

## Menu

**Components:**  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** none  

## EnableDisableHistory

**Components:**  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** none  

## StatusUpdate

**Components:**  
**Active:** true  
**Parent:** [Canvas](#canvas)  
**Children:** none  

## EventSystem

**Components:**  
**Active:** true  
**Parent:** none  
**Children:** none  

## CloudRecognition

**Components:**  
**Active:** true  
**Parent:** none  
**Children:** [ImageTarget](#imagetarget)  

## ImageTarget

**Components:**  
**Active:** true  
**Parent:** [CloudRecognition](#cloudrecognition)    
**Children:** none  

## LastTarget

**Components:**  
**Active:** true  
**Parent:** none  
**Children:** none  

## ButtonObjectPool

**Components:**  
**Active:** true  
**Parent:** none  
**Children:** none  

## LeanTouch

**Components:**  
**Active:** true  
**Parent:** none  
**Children:** none  
