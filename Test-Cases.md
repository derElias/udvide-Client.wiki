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


**Test:** Scan Target    
**Steps:**    
1.) Start App     
2.) Keep a distance of about about 15-20cm between target and device    
3.) Focus the target with Camera    
4.) Wait up to 5 seconds   
**Times to repeat:** about 30 times with diffrent targets    
**Expected Result:** Target Text gets displayed in the middle of the target   
**Observation:** after 3 seconds, Target Text gets displayed in the middle of the target     


**Test:** Toggle Flashlight      
**Steps:**    
1.) Click on the Flashlight Icon   
2.) Wait a moment, then click it again    
**Times to repeat:** 50   
**Expected Result:** Flashlight turns on/off when the button is pushed    
**Observation:**   Flashlight always turns on/off   

**Test:** History Menu   
**Steps:**    
1.) Start App     
2.) Click on History Icon   
**Times to repeat:** 100   
**Expected Result:** History Menu comes up, showing the Text of the most recently scanned Target and a Scroll View with Buttons for each Target that are stored in the targetHistory.json file. The text on the Button is the name of the Target    
**Observation:** After repeating it for about 25 Times the history is opened but the Target name and the delete icon are not shown. The buttons are still there and working. see issue [#20](https://github.com/derElias/udvide-Client/issues/20)   


**Test:**  Menu Button    
**Steps:**   
1.) Start App  
2.) Click on the Menu Button   
**Times to repeat:** 100   
**Expected Result:** Menu is always shown up/closed when button is pushed. If the History is open this should be closed.  
**Observation:** History is always closed and menu is always shown up.   

**Test:** Smoke Test   
**Steps:**    
0.) What to do  
--> expected outcome  
1.) Start the Application  
--> Launch the app without problems  
2.) Check if the Camera focus works  
--> Camera focus works  
3.) Scan a Target with flashlight on/off   
--> Target text gets displayed in the middle of the target  
4.) Click on the flashlight icon a few times  
--> toggles the flashlight of the device  
5.) Scan another target  
--> Target text gets displayed in the middle of the target  
6.) Pinch/Spread the text of a target  
--> Text changes size, but remains in the middle of the target  
7.) Scan more targets  
--> text gets displayed as expected  
8.) Click the Menu button  
--> Menus comes up  
9.) Press the FHWS button   
--> opens the fhws.de site in the browser  
10.) Press the Facebook button   
--> shows the fhws facebook site (in the facebook app if it exists else open in browser)  
11.) Click the History button  
--> Brings up the history menu, with the text of the most recently scanned target and a scroll view with buttons for each target in the targetHistory.json file  
12.) Scroll through the buttons  
--> scrolling works  
13.) Click on the buttons  
--> brings up the text of the target the button was made for   
14.) Click on the delete icon to delete some scanned Targets from the History    
--> The Targets get removed from the history and their buttons disappears  
15.) Now scan some more targets  
--> once again no problems with scanning  
16.) Open the history menu again  
--> the text of the most recently scanned target gets shown and there is a button for each target in the current history  
17.) Minimize the application and open it again   
--> no crash, you can continue using the app as normal  
18.) Scan another Targets  
--> no problem  
19.) Check the History again  
--> results as expected  
**Times to repeat:** 20   
**Expected Result:** The application is allways working as it should, no crashes or frezzes.   
**Observation:**   The app works as it should.   

# TargetHistoryTest

To test the TargetHistory, attach the TargetHistoryTest Script in the Assets/UdvideScripts/HistoryScripts folder to an active GameObject in the Scene and run the Scene. This should produce a File called "log.txt" in the external storage that tells you if a test went wrong