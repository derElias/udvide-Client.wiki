[<div align="left">Back To: Requirements For Development](https://github.com/derElias/udvide-Client/wiki/Requirements-For-Development)

---



1. Install [Unity3D](https://store.unity.com/de/?_ga=2.216510422.1388146578.1499082851-1101177682.1499082851) (we used Unity version 5.6.0f3 during development) ***[HowTo](https://www.youtube.com/watch?v=jkV5X6FWvrM)***
1. Clone the [Client Repository](https://github.com/derElias/udvide-Client) ***[HowTo](https://www.youtube.com/watch?v=O72FWNeO-xY) (Repository is outdated right now, you need to get the project form somewhere else)  ***
1. Add the used [Assets](https://github.com/derElias/udvide-Client/wiki/Assets) (they should already exists after cloning) ***[HowTo](https://www.youtube.com/watch?v=uPK6oKQun0A)***
1. Create a [Vuforia account](https://developer.vuforia.com/)
1. Go to [Vuforias DevPortal](https://developer.vuforia.com/) and add a license key
1. Then add a Cloud Database under Target Manager ***[HowTo](https://www.youtube.com/watch?v=ebPJjdkRW8g&t=547s)***
1. Open the Unity Project and open the AR Scene under UdvideScripts folder
1. Click on the ARCamera Gameobject and click on open Vuforia configuration in the inspector  
1. Add your App license key in the corresponding field  
1. Click on the CloudRecognition and add the Client Access Keys
1. In the SimpleCloudHandler component under ip, you put the ip address of the server

---
[<div align="right">Go To: Scripting](https://github.com/derElias/udvide-Client/wiki/Scripting)