[<div align="left">Go To: HistoryScrollList](https://github.com/derElias/udvide-Client/wiki/HistoryScrollList)

---

# ImportLastTarget

`public class ImportLastTarget : MonoBehaviour`  
Script to load the text from the most recently scanned Target to [[HistoryText|AR Scene#historytext]]  
Component of: [[LastTarget|AR Scene#lasttarget]]  
[Sourcecode]()

# Fields

### historyText
`public GameObject historyText`  
The GameObject [[HistoryText|AR Scene#historytext]], that displays the text of a Target in the history menu

# Methods

### GetLastTarget()
`public void GetLastTarget()`  
Takes the most recently scanned Target from the target history and puts its text in [[HistoryText|AR Scene#historytext]]. Sets Text to "History is empty", if the history is empty

---

[<div align="right">Go To: LoadContentButton](https://github.com/derElias/udvide-Client/wiki/LoadContentButton)