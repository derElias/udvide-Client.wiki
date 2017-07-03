# AR Scene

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
        * [History](#historytext)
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
        * [Text](#text)
      * [DeleteNoButton](#deletenobutton)
        * [Text](#text)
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

### ARCamera

Components:  
Active: true  
Parent: none  
Children: [Camera](#camera)  

### Camera

Components:  
Active: true  
Parent: [ARCamera](#arcamera)  
Children: [BackgroundPlane](#backgroundplane)  

### BackgroundPlane

Components:  
Active: true  
Parent: [Camera](#camera)  
Children: none  

### Canvas

Components:  
Active: true  
Parent: none  
Children: [MenuPanel](#menupanel), [HistoryPanel](#historypanel)  

### MenuPanel

Components:  
Active: true  
Parent: [Canvas](#canvas)  
Children: [FHWS](#fhws), [Facebook](#facebook)  

### FHWS

Components:  
Active: true  
Parent: [MenuPanel](#menupanel)  
Children: none  

### Facebook

Components:  
Active: true  
Parent: [MenuPanel](#menupanel)  
Children: none  

### HistoryPanel

Components:  
Active: false  
Parent: [Canvas](#canvas)  
Children: [ButtonPanel](#buttonpanel)  

### ButtonPanel

Components:  
Active: true  
Parent: [HistoryPanel](#historypanel)  
Children: [Scroll View](#scroll-view)  

### Scroll View

Components:  
Active: true  
Parent: [ButtonPanel](#buttonpanel)  
Children: [Viewport](#viewport), [Scrollbar Horizontal](#scrollbar-horizontal)  

### Viewport

Components:  
Active: true  
Parent: [Scroll View](#scroll-view)  
Children: [Content](#content)  

### Content

Components:  
Active: true  
Parent: [Viewport](#viewport)  
Children: none  

### Scrollbar Horizontal

Components:  
Active: true  
Parent: [Scroll View](#scroll-view)  
Children: none  

### Sliding Area

Components:  
Active: true  
Parent: [Scrollbar Horizontal](#scrollbar-horizontal)
Children: none  

### Handle

Components:  
Active: true  
Parent: none  
Children: none  

### Scrollbar Verical

Components:  
Active: true  
Parent: [Scroll View](#scroll-view)  
Children: none  

### Sliding Area

Components:  
Active: true  
Parent: none  
Children: none  

### Handle

Components:  
Active: true  
Parent: none  
Children: none  

### History Scroll View

Components:  
Active: true  
Parent: none  
Children: none  

### Viewport

Components:  
Active: true  
Parent: none  
Children: none  

### History

Components:  
Active: true  
Parent: none  
Children: none  

### Scrollbar Horizontal

Components:  
Active: true  
Parent: none  
Children: none  

### Sliding Area

Components:  
Active: true  
Parent: none  
Children: none  

### Handle

Components:  
Active: true  
Parent: none  
Children: none  

### Scrollbar Vertical

Components:  
Active: true  
Parent: none  
Children: none  

### Sliding Area

Components:  
Active: true  
Parent: none  
Children: none  

### Handle

Components:  
Active: true  
Parent: none  
Children: none  

### DeleteHandler

Components:  
Active: true  
Parent: none  
Children: none  

### DeleteConfirmWindow

Components:  
Active: false  
Parent: none  
Children: none  

### Message

Components:  
Active: true  
Parent: none  
Children: none  

### DeleteYesButton

Components:  
Active: true  
Parent: none  
Children: none  

### Text

Components:  
Active: true  
Parent: none  
Children: none  

### DeleteNoButton

Components:  
Active: true  
Parent: none  
Children: none  

### Text

Components:  
Active: true  
Parent: none  
Children: none  

### MenuBar

Components:  
Active: true  
Parent: [Canvas](#canvas)  
Children: none  

### Flashlight

Components:  
Active: true  
Parent: [Canvas](#canvas)  
Children: none  

### History

Components:  
Active: true  
Parent: [Canvas](#canvas)  
Children: none  

### EnableDisableMenu

Components:  
Active: true  
Parent: [Canvas](#canvas)  
Children: none  

### Menu

Components:  
Active: true  
Parent: [Canvas](#canvas)  
Children: none  

### EnableDisableHistory

Components:  
Active: true  
Parent: [Canvas](#canvas)  
Children: none  

### StatusUpdate

Components:  
Active: true  
Parent: [Canvas](#canvas)  
Children: none  

### EventSystem

Components:  
Active: true  
Parent: none  
Children: none  

### CloudRecognition

Components:  
Active: true  
Parent: none  
Children: none  

### ImageTarget

Components:  
Active: true  
Parent: none  
Children: none  

### LastTarget

Components:  
Active: true  
Parent: none  
Children: none  

### ButtonObjectPool

Components:  
Active: true  
Parent: none  
Children: none  

### LeanTouch

Components:  
Active: true  
Parent: none  
Children: none  


