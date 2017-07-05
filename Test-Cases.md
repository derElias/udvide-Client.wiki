WIP

# Scanning Test 
Testing the time (in sconds) it takes from tracking a Target to displaying the Text
We test 3 diffrent distances: 10cm, 20cm, 30cm  
And 3 diffrent sizes for the Target: 6x6cm, 8x8cm, 10x10cm

### HTC Desire X 
|Target|Distance|Time 1|Time 2|Time 3|Average|
|---|---|---|---|---|
|S|S|3|-|5|
|S|M|-|-|-|
|S|L|-|-|-|
|M|S|3|3|5|
|M|M|3|-|4|
|M|L|3|-|-|
|L|S|3|2|2|
|L|M|3|4|-|
|L|L|3|2|4|

### VGA Webcam 
|Target|Distance|Time 1|Time 2|Time 3|Average|
|---|---|---|---|---|
|S|S|4|3|3|
|S|M|-|3|-|
|S|L|-|-|-|
|M|S|3|2|3|
|M|M|5|3|-|
|M|L|-|-|-|
|L|S|3|2|3|
|L|M|2|3|3|
|L|L|-|4|2|

### Device3 
|Test|Time 1|Time 2|Time 3|Average|
|---|---|---|---|
|Target|Distance|Time 1|Time 2|Time 3|Average|
|---|---|---|---|
|S|S||||
|S|M||||
|S|L||||
|M|S||||
|M|M||||
|M|L||||
|L|S||||
|L|M||||
|L|L||||

# Final Test Case

//Potential example test?

**Test:** Scann Target  
**Steps:**  
1.) Start App
2.) Focus Target with Camera  
3.) Wait up to 5 seconds  
**Expected Result:** Target Text gets displayed in the middle of the Target  
**Observation:** after 3 seconds, Target Text gets displayed in the middle of the Target  

**Test: Toggle Flashlight**   
**Steps:**  
1.) Click on the Flashlight Icon  
2.) Wait a moment, then click it again  
3.) Repeat a few times  
**Expected Result:** Flashlight turns on/off when the button is pushed   
**Observation:**   


**Test:** History Menu  
**Steps:** 
1.) Start App  
2.) Click on History Icon  
**Expected Result:** History Menu comes up, showing the Text of the most recently scanned Target and a Scroll View with Buttons for each Target that are stored in the targetHistory.json file. The text on the Button is the name of the Target  
**Observation:** as expected


**Test: Menu Button**   
**Steps:**  
1.)  
2.)  
**Expected Result:**   
**Observation:**   


//Some things to test
-> Scann a Target
-> Text gets displayed in the middle, focus works
-> Zoom in on the Text that gets displayed
-> Scann another Target  
-> Activate Flashlight
-> Scan a third target  
-> Deactivate Flashlight
-> Click on History
-> History shows the Text of the last scanned Target and has a scroll view with buttons for each Target that you scanned
-> When clicking on the Buttons, it'll bring up the text from the Target
-> When clicking on the delete Icon it will bring up a Window that asks you if you really want to delete this Target from your history
-> You can cancel the deletion by clicking No or clicking somewhere outside the Window
-> If you click yes the Target gets deleted from the history (and scrollbar refreshes) 


**Test:**   
**Steps:**  
1.)  
2.)  
3.)  
**Expected Result:**   
**Observation:**   


# TargetHistoryText

To test the TargetHistory, attach the TargetHistoryTest Script to an active GameObject in the Scene and run the Scene. This should produce a File called "log.txt" in the external storage that tells you if a test went wrong