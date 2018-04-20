# Part I:
## Step Counter App
### Create a mobile application with the following requirements. 
### The main activity should display a simple UI like this.
I have created a new layout file for this purpose and the code for that file is 
```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:gravity="center"
    android:layout_width="match_parent"
    android:layout_height="match_parent">
    <TextView
        android:id="@+id/tv_steps"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:gravity="center"
        />
    <Button
        android:id="@+id/btn_start"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Start Pedometer"
        />
    <Button
        android:id="@+id/btn_stop"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Stop Pedometer"
        />
</LinearLayout>
```
It's just a simple linear layout with one text view for printing the number of steps and two buttons one for starting the counter for step and one for stopping the counting of steps.

![UI ](https://github.com/liaquat85/CSEE5590-Web-Cloud-Mobile/blob/master/Lab%202/1.png)
 
### 3. When a user clicks on start pedometer, moves around the app should count the steps. When the stop pedometer button is clicked the count should stop irrespective of motion. 
Since this needs an android phone which I do not have I am using the picture given in the instructions of the assignment.

![Counted Step](https://github.com/liaquat85/CSEE5590-Web-Cloud-Mobile/blob/master/Lab%202/2.png)

### 4.	Follow the TODO instructions given in the MainActivity.java file 
the code snippets for TODO are as follows
```
        // TODO: 1. Get an instance of the SensorManager and assign it to the variable 'sensorManager'
        sensorManager = (SensorManager) getSystemService(SENSOR_SERVICE);
        sensor = sensorManager.getDefaultSensor(Sensor.TYPE_ACCELEROMETER);
                    //Also get an instance of approriate sensor and assign it the variable 'sensor'
        //TODO: 2. Create an instance of StepDetector &assign it to variable 'simpleStepDetector' and register a listener on it
        simpleStepDetector = new StepDetector();
        simpleStepDetector.registerListener(this);
        //TODO: 3. Get the views from the activity_main.xml and assign to variables 'TvSteps','BtnStart','BtnStop' variables suitably
        TvSteps = (TextView) findViewById(R.id.tv_steps);
        BtnStart = (Button) findViewById(R.id.btn_start);
        BtnStop = (Button) findViewById(R.id.btn_stop);
```
the code is just making manager to manage the sensor and then selecting the accelerometer and then make a new function on for stepdetector from the class and in the end just showing the number of steps it counted on the UI.

# PART II
## Create a mobile application with the following requirements. The application should have good UI/UX.
##1.	Create an app that recognizes the facial features in a given picture and gives details about the status of their eyes and smile etc.This will be a good place to start. Use your own image input. Optional: Add face tracking feature that detects faces in a given video in your app. 
##2.	Represent the results obtained in interesting views and layouts
