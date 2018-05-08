## Assignment Overview
The following assignment focus on to make one familiar with Android programming advanced topics like SQLite, speech to text and text to speech.

I have made an app for task list, which has following properties.
You can add a task by clicking mic button and then adding the task(Text to Speech)
You can listen to your task list by clicking on listen to task button and the data you entered will be added to the Firebase database. 
![1](https://github.com/liaquat85/CSEE5590-Web-Cloud-Mobile/blob/master/Lab%203/1.JPG)

I have included the Firebase database in the project by adding the project to the google firebase and then connecting the app through Google Firebase by adding all the required libraries. 
![2](https://github.com/liaquat85/CSEE5590-Web-Cloud-Mobile/blob/master/Lab%203/2.JPG)

## Lab Assignment
Create a mobile application which integrates the below features into one application:
1. Speech to text
```
 items.get(position).setQuantity(quantity);
        TaskItem editedItem = items.get(position);

        String key = editedItem.getName();
        taskDatabase.child(key).setValue(quantity);

        mTextToSpeech.speak("New task " + editedItem.getName() + " is added " , TextToSpeech.QUEUE_FLUSH, null, null);
        mAdapter.notifyDataSetChanged();
```

2. Text to speech
```
   private void startVoiceInput() {
        Intent intent = new Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH);
        intent.putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL, RecognizerIntent.LANGUAGE_MODEL_FREE_FORM);
        intent.putExtra(RecognizerIntent.EXTRA_LANGUAGE, Locale.getDefault());
        intent.putExtra(RecognizerIntent.EXTRA_PROMPT, SPEECH_TO_TEXT_PROMPT);
        try {
            startActivityForResult(intent, REQ_CODE_SPEECH_INPUT);
        } catch (ActivityNotFoundException a) {
            a.printStackTrace();
        }
    }

    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        super.onActivityResult(requestCode, resultCode, data);

        switch (requestCode) {
            case REQ_CODE_SPEECH_INPUT: {
                if (resultCode == RESULT_OK && null != data) {
                    ArrayList<String> result = data.getStringArrayListExtra(RecognizerIntent.EXTRA_RESULTS);
                    TaskItem newTaskItem = new TaskItem(result.get(0).substring(0, 1).toUpperCase() + result.get(0).substring(1), 1);

                    String key = newTaskItem.getName();
                    Integer value = newTaskItem.getQuantity();

                    taskDatabase.child(key).setValue(value);

                    //items.add(newTaskItem);
                    mAdapter.notifyDataSetChanged();
                }
                break;
            }
        }
    }

    private void readTaskList() {
        for (TaskItem taskItem : items) {
            String toRead = taskItem.getQuantity() + " " + taskItem.getName();
            mTextToSpeech.speak(toRead, TextToSpeech.QUEUE_ADD, null, null);
        }
    }
```
![3](https://github.com/liaquat85/CSEE5590-Web-Cloud-Mobile/blob/master/Lab%203/3.JPG)
3. Firebase
```
private void rateApp(){
        Intent redirect = new Intent(MainActivity.this, RateUs.class);
        startActivity(redirect);
    }
```
```
package com.jarrm5.sqlitespeechtotextapp;

import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.view.View;
import android.widget.Button;
import android.widget.ImageButton;
import android.widget.NumberPicker;

import java.text.NumberFormat;


public class RateUs extends AppCompatActivity {

    private NumberPicker mItemQuantity;
    private Button mSumbit;
    private final static int MAX_QUANTITY = 5;
    private final static int MIN_QUANTITY = 1;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_rate_us);

        mItemQuantity = (NumberPicker) findViewById(R.id.edit_rate);
        mItemQuantity.setMaxValue(MAX_QUANTITY);
        mItemQuantity.setMinValue(MIN_QUANTITY);

        mSumbit = (Button) findViewById(R.id.btnsubmit);

        mSumbit.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                rateApp();
            }
        });


    }

    private void rateApp(){
        
    }
}
```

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
tasklist adapter
```
package com.jarrm5.sqlitespeechtotextapp;

import android.content.Context;
import android.graphics.drawable.GradientDrawable;
import android.support.v4.app.FragmentActivity;
import android.support.v4.app.FragmentManager;
import android.support.v4.content.ContextCompat;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import android.widget.ArrayAdapter;
import android.widget.CheckBox;
import android.widget.ImageButton;
import android.widget.TextView;
import java.util.List;

public class TaskItemAdapter extends ArrayAdapter<TaskItem>  {

    //Need a reference to FragmentManager to be able to display the
    //dialog fragment when the edit button is tapped.
    private FragmentManager mFragmentManager;

    private ListViewListener mListViewListener;

    public interface ListViewListener{
        void onDeleteGroceryItem(int position);
    }

    public TaskItemAdapter(Context context, List<TaskItem> taskItems) {
        super(context, 0, taskItems);
        //Save a reference to MainActivity's FragmentManager in order to show the edit grocery item dialog.
        //Since the main activity inherits from the DialogActivity and is passed to this class
        //as a context object by default, we have access to the tools needed to show the dialog.
        FragmentActivity baseActivity = (FragmentActivity) context;
        mFragmentManager = baseActivity.getSupportFragmentManager();
    }

    /*
        Initialize all list item elements.
        Will also listen for click events for editing and deleting.
     */
    @Override
    public View getView(final int position, View convertView, ViewGroup parent) {

        View listItemView = convertView;
        if (listItemView == null) {
            listItemView = LayoutInflater.from(getContext()).inflate(
                    R.layout.task_list_item, parent, false);
        }

        final TaskItem current = getItem(position);

//        TextView mItemQuantity = listItemView.findViewById(R.id.item_quantity);
        TextView mItemName = listItemView.findViewById(R.id.item_name);
        ImageButton mItemEdit = listItemView.findViewById(R.id.btnEdit);
        ImageButton mItemDelete = listItemView.findViewById(R.id.btnDelete);
        CheckBox mCheckBox = listItemView.findViewById(R.id.item_check);

//        GradientDrawable mItemQuantityCircle = (GradientDrawable) mItemQuantity.getBackground();
        GradientDrawable mItemEditCircle = (GradientDrawable) mItemEdit.getBackground();
        GradientDrawable mItemDeleteCircle = (GradientDrawable) mItemDelete.getBackground();

        int backgroundColor = getBackgroundColor(position);

//        mItemQuantityCircle.setColor(backgroundColor);
        mItemEditCircle.setColor(ContextCompat.getColor(getContext(),R.color.edit_background));
        mItemDeleteCircle.setColor(ContextCompat.getColor(getContext(),R.color.edit_background));

//        mItemQuantity.setText(Long.toString(current.getQuantity()));
        mItemName.setText(current.getName());

        mItemDelete.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                mListViewListener.onDeleteGroceryItem(position);
            }
        });

        mItemEdit.setOnClickListener(new View.OnClickListener(){
            @Override
            public void onClick(View view){
                showEditDialogFragment(current,position);
            }
        });

        return listItemView;
    }

    public void setItemDeleteListener(ListViewListener listener){
        this.mListViewListener = listener;
    }

    /*
        Display the dialog fragment for editing a grocery item
     */
    public void showEditDialogFragment(TaskItem taskItem, int position) {
        TaskItemEditDialogFragment taskItemEditDialogFragment = new TaskItemEditDialogFragment();
        //bypass the dialogfragment's zero constructor rule and pass the item to the fragment via setter
        taskItemEditDialogFragment.SetGroceryItem(taskItem);
        taskItemEditDialogFragment.setmGroceryItemPosition(position);
        taskItemEditDialogFragment.show(mFragmentManager, "TaskItemEditDialogFragment");
    }

    /*
        A method to give the drawable quantity textviews a background color upon init.
     */
    private int getBackgroundColor(int position) {
        int colorResourceId;

        int colorCode = (position % 4);

        switch (colorCode) {
            case 0:
                colorResourceId = R.color.red;
                break;
            case 1:
                colorResourceId = R.color.blue;
                break;
            case 2:
                colorResourceId = R.color.yellow;
                break;
            case 3:
                colorResourceId = R.color.green;
                break;
            default:
                colorResourceId = R.color.red;
                break;
        }
        return ContextCompat.getColor(getContext(),colorResourceId);
    }
}
```
 

I have added the functionality of rating in the new activity when user enter the value and click the submit button then that value is passed to firebasedatabase. 
![4](https://github.com/liaquat85/CSEE5590-Web-Cloud-Mobile/blob/master/Lab%203/4.JPG)
