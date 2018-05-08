## Assignment Overview
The following assignment focus on to make one familiar with Android programming advanced topics like SQLite, speech to text and text to speech.

I have made a app for task list, which has following properties.
You can add a task by clicking mic button and then adding the task(Text to Speech)
You can listn to your task list by clicking on listen to task button 
and the data you entered will be added to the Firebase database. 
image2

I have included the Firebase database in the project by adding the project to the google firebase and then connecting the app through Google Firebase by adding all the required libraries. 
image1

For listing the task I have made a task list java class adapter. 
```
package com.jarrm5.sqlitespeechtotextapp;

public class TaskItem {

    private String name;
    private int quantity;
    private boolean check;

    public TaskItem(String name){
        this.name = name;
        this.quantity = 1;

    }

    public TaskItem(String name, int quantity){
        this.name = name;
        this.quantity = quantity;

    }

    public TaskItem(String name, int quantity, boolean check){
        this.name = name;
        this.quantity = quantity;
        this.check = check;

    }

    public String getName() {
        return name;
    }

    public int getQuantity() {
        return quantity;
    }
    public void setName(String name) {
        this.name = name;
    }

    public void setQuantity(int quantity) {
        this.quantity = quantity;
    }

    public boolean setCheck(){
        if(check)
            return true;
        else
            return false;

    }
}
```
 

## Lab Assignment
Create a mobile application which integrates the below features into one application:
1. Speech to text
2. Text to speech
3. SQLite


In case you don’t have an android device for this assignment you can pair up with another student to complete this lab assignment. However, you will be required to perform the following tasks as well:
 Add rating your application feature from the scale of 1 to 5
 Use firebase storage to store the rating and perform CRUD operations on it
Please remember to mention your teammate name in google lab submission link, wiki report and Turnitin assignment.
Turnitin submission should be done by only one member of the team and GitHub submission need to be done by both the team members along with google lab submission.

