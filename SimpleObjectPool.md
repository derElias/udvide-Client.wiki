[<div align="left">Go To: LoadContentButton](https://github.com/derElias/udvide-Client/wiki/LoadContentButton)

---

# SimpleObjectPool

`public class SimpleObjectPool : MonoBehaviour`  
A very simple object pooling class  
Script can be found on Unity's website ([Source](https://unity3d.com/de/learn/tutorials/topics/user-interface-ui/shopscrolllist-script?playlist=17111))  
In our case it creates/loads/returns the [[LoadContentButtons|Prefabs#loadcontentbutton]] in [[Content|AR Scene#content]]  
Component of: [[ButtonObjectPool|AR Scene#buttonobjectpool]]  
[Sourcecode]()

# Summary

## Fields  
|Access|Type|Name|Comment|
|---|---|---|---|
|public|GameObject|prefab|the prefab that this object pool returns instances of|
|private|Stack<GameObject>|inactiveInstances|collection of currently inactive instances of the prefab|

## Methods

|Access|Returns|Method|Comment|
|---|---|---|---|
|public|GameObject|GetObject()|Returns an instance of the prefab|
|public|void|ReturnObject(GameObject toReturn)|Return an instance of the prefab to the pool|

# Fields

###
`public GameObject prefab`  
the prefab that this object pool returns instances of

###
`private Stack<GameObject> inactiveInstances = new Stack<GameObject>()`  
collection of currently inactive instances of the prefab

# Methods

### 
`public GameObject GetObject()`  
Returns an instance of the prefab  

|Returns||
|---|---|
|GameObject|A instance of the prefab|

### 
`public void ReturnObject(GameObject toReturn)`  
Return an instance of the prefab to the pool

|Parameters||
|---|---|
|toReturn|GameObject: The instance you want to return to the pool|

---

# Class PooledObject
`public class PooledObject : MonoBehaviour`  
a component that simply identifies the pool that a GameObject came from

# Fields

### pool
`public SimpleObjectPool pool`  

---

[<div align="right">Go To: Target](https://github.com/derElias/udvide-Client/wiki/Target)