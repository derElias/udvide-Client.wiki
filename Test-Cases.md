[<div align="left">Go To: Prefabs](https://github.com/derElias/udvide-Client/wiki/Prefabs)

---

# Scanning Test 
Testing the time (in seconds) it takes from tracking a Target to displaying the Text  
We tested 3 different distances: 10cm, 20cm, 30cm and 3 different sizes for the Target: 6x6cm, 8x8cm, 10x10cm with different devices


### HTC Desire X 
|Target|Distance|Time 1|Time 2|Time 3|
|---|---|---|---|---|
|6x6cm|10cm|3|-|5|
|6x6cm|20cm|-|-|-|
|6x6cm|30cm|-|-|-|
|8x8cm|10cm|3|3|5|
|8x8cm|20cm|3|-|4|
|8x8cm|30cm|3|-|-|
|10x10cm|10cm|3|2|2|
|10x10cm|20cm|3|4|-|
|10x10cm|30cm|3|2|4|

### VGA Webcam 
|Target|Distance|Time 1|Time 2|Time 3|
|---|---|---|---|---|
|6x6cm|10cm|4|3|3|
|6x6cm|20cm|-|3|-|
|6x6cm|30cm|-|-|-|
|8x8cm|10cm|3|2|3|
|8x8cm|20cm|5|3|-|
|8x8cm|30cm|-|-|-|
|10x10cm|10cm|3|2|3|
|10x10cm|20cm|2|3|3|
|10x10cm|30cm|-|4|2|


### OnePlus 3
|Target|Distance|Time 1|Time 2|Time 3|
|---|---|---|---|---|
|6x6cm|10cm|4|3|3|
|6x6cm|20cm|3|2|2|
|6x6cm|30cm|3|3|3|
|8x8cm|10cm|4|4|3|
|8x8cm|20cm|3|3|4|
|8x8cm|30cm|3|3|3|
|10x10cm|10cm|3|2|2|
|10x10cm|20cm|3|4|2|
|10x10cm|30cm|3|2|4|


### What distance do people have, when they track a marker?  
We let our test candidates scan a target and measured the distance between device and marker.  
We used the HTC Desire X and a 8x8cm marker  
First value is the persons first attempt to scan the marker, second value is when the text got displayed:  
Person 1: 25cm -> 15cm  
Person 2: 10cm -> 15cm  
Person 3: 20cm -> 20cm  
Person 4: 15cm -> 15cm  
Person 5: 35cm -> 20cm  

### Conclusion
The Average time to display the Text is about 3 seconds and the time doesn't really vary when the marker gets harder to track. Changing the marker size or the distance to it seems to have similar results for the tracking.  
The Camera is obviously very important for the tracking. With a good camera you are able to track a smaller targer or at a bigger distance.  
An 8x8cm marker seems to have a good size for our usage. It's not too big, so it won't take up too much space, but it's also not too small so the tracking is still good enough for medium range even without a good Camera.

# Final Test Case

If a test is going wrong please open an issue with the Test Case and Observation.   

**Test:** Test Name   
**Steps:** Steps to reproduce   
1.)    
2.)   
**Times to repeat:** How many times   
**Expected Result:**  What should happen   
**Observation:**  What actually happens   

**Testing Times**   
S: 25 Times   
M: 50 Times   
L: 100 Times      


**Test:** Scan Target    
**Steps:**    
1.) Start App     
2.) Keep a distance of about about 15-20cm between target and device    
3.) Focus the target with Camera    
4.) Wait up to 5 seconds   
**Times to repeat:** S    
**Expected Result:** Target Text gets displayed in the middle of the Target   
**Observation:** after 3 seconds, Target Text gets displayed in the middle of the Target     


**Test:** Toggle Flashlight      
**Steps:**    
1.) Click on the Flashlight Icon   
2.) Wait a moment, then click it again    
**Times to repeat:** L   
**Expected Result:** Flashlight turns on/off when the button is pushed    
**Observation: **   Flashlight allways turns on/off   


**Test:** History Menu   
**Steps:**    
1.) Start App     
2.) Click on History Icon   
**Times to repeat:** L   
**Expected Result:** History Menu comes up, showing the Text of the most recently scanned Target and a Scroll View with Buttons for each Target that are stored in the targetHistory.json file. The text on the Button is the name of the Target    
**Observation:** After repeating it for about 20 Times the history is opened but the Target name and the delete icon are not shown. The buttons are still there and working. see issue [#20](https://github.com/derElias/udvide-Client/issues/20)   


**Test:**  Menu Button    
**Steps:**   
1.) Start App  
2.) Click on the Menu Button   
**Times to repeat:** L    
**Expected Result:** Menu is allways shown up/closed when button is pushed. If the History is open this should be closed.  
**Observation:** History is allways closed and menu is allways shown up.   

**Test:** Smoke Test   
**Steps:**    
1.) Open the Application    
2.) Scan a few Targets with flashlight on/off   
3.) Zoom in and out   
4.) Click the Menu button a few times   
5.) Click the History button a few times   
6.) Delete some scanned Targets from the History    
7.) Press the Scan and FHWS Buttons   
8.) Scan another Targets   
9.) Minimize the application and open it again   
10.) Scan another Targets   
**Times to repeat:** M   
**Expected Result:** The application is allways working as it should, no crashes or frezzes.   
**Observation:**   The app works as it should.   

//Some things to test  
-> Scann a Target  
-> Text gets displayed in the middle, focus works  
-> Zoom in on the Text that gets displayed  
-> Scan another Target    
-> Activate Flashlight  
-> Scan a third target    
-> Deactivate Flashlight  
-> Click on History  
-> History shows the Text of the last scanned Target and has a scroll view with buttons for each Target that you scanned  
-> When clicking on the Buttons, it'll bring up the text from the Target  
-> When clicking on the delete Icon it will bring up a Window that asks you if you really want to delete this Target from your history  
-> You can cancel the deletion by clicking No or clicking somewhere outside the Window  
-> If you click yes the Target gets deleted from the history (and scrollbar refreshes)   


# TargetHistoryTest

To test the TargetHistory, attach the TargetHistoryTest Script in the Assets/UdvideScripts/HistoryScripts folder to an active GameObject in the Scene and run the Scene. This should produce a File called "log.txt" in the external storage that tells you if a test went wrong