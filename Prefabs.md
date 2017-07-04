# Prefabs

[What is a Prefab](https://docs.unity3d.com/Manual/Prefabs.html)
The 

# LoadContentButton

### Gameobject Hirarchy:  

* [LoadContentButton](#loadcontentbutton)
  * [Text](#text)
  * [DeleteButton](#deletebutton)
    * [Image](#image)

## LoadContentButton

The button that allows to display the text of a specific target in [[historyText|AR Scene#historyText]]

**Relevant Components:** [[LoadContentButton|LoadContentButton]]  
**Active:** true  
**Parent:** none  
**Children:** [Text](#text), [DeleteButton](#deletebutton)  

## Text

The text on [LoadContentButton](#loadcontentbutton). Shows the name of the target

**Relevant Components:**  
**Active:** true  
**Parent:** [LoadContentButton](#loadcontentbutton)  
**Children:** none  

## DeleteButton

Is a button on [LoadContentButton](#loadcontentbutton), that opens a window ([[DeleteConfirmWindow|AR Scene#deleteconfirmwindow]]) when pushed

**Relevant Components:** [[DeleteButton|DeleteButton]]  
**Active:** true  
**Parent:** [LoadContentButton](#loadcontentbutton)  
**Children:** [Image](#image)  

## Image

**Relevant Components:**  
**Active:** true  
**Parent:** [DeleteButton](#deletebutton)  
**Children:** none  
