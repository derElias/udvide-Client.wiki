[<div align="left">Go To: TargetHistory](https://github.com/derElias/udvide-Client/wiki/TargetHistory)

---

# Prefabs

[What is a Prefab?](https://docs.unity3d.com/Manual/Prefabs.html)  
Right now there is only one prefab we created for this project.

# LoadContentButton

A LoadContentButton will be created for each target in the targetHistory.json file. The buttons will be a child of [[Content|AR Scene#content]].

### Gameobject Hirarchy:  

* [LoadContentButton](#loadcontentbutton)
  * [Text](#text)
  * [DeleteButton](#deletebutton)
    * [Image](#image)

## LoadContentButton

The button that allows to display the text of a specific target in [[historyText|AR Scene#historytext]]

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

The Icon on the [DeleteButton](#deletebutton)

**Relevant Components:**  
**Active:** true  
**Parent:** [DeleteButton](#deletebutton)  
**Children:** none  

---

[<div align="right">Go To: Test Cases](https://github.com/derElias/udvide-Client/wiki/Test-Cases)