# Create an Android application with following web pages:
## 1. Welcome page to show the application name and should have two buttons as follows:
### * Sign In
### * SignUp
I have made separate activities for each option. So the main page is as follows
image1

as shown above, it has two option SignIn and SignUp. I have used a background image to give the application a new look. 
The java code for the main application is
```
package com.example.android.login;

import android.content.Intent;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.view.View;
import android.widget.EditText;
import android.widget.TextView;

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
    }

    public void signIn(View view) {
        Intent redirect = new Intent(MainActivity.this, SignIn.class);
           startActivity(redirect);

    }

    public void signUp(View view) {
        Intent redirect = new Intent(MainActivity.this, SignUp.class);
           startActivity(redirect);

    }




}
```

and XML code is 
```
<?xml version="1.0" encoding="utf-8"?>
<android.support.constraint.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context="com.example.android.login.MainActivity">




       <Button
        android:id="@+id/btn_sign_in"
        android:layout_width="139dp"
        android:layout_height="58dp"
        android:layout_centerHorizontal="true"
        android:layout_marginBottom="312dp"
        android:onClick="signIn"
        android:text="SIGN IN"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent" />

    <Button
        android:id="@+id/btn_sing_up"
        android:layout_width="142dp"
        android:layout_height="58dp"
        android:layout_centerHorizontal="true"
        android:layout_marginBottom="232dp"
        android:onClick="signUp"
        android:text="SIGN UP"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent" />

    <ImageView
        android:id="@+id/photo_image_view"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:scaleType="centerCrop"
        android:src="@mipmap/login"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <TextView
        android:id="@+id/titleView"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Welcome Application"
        android:textAppearance="?android:attr/textAppearanceLarge"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintHorizontal_bias="0.502"
        app:layout_constraintLeft_toLeftOf="parent"
        app:layout_constraintRight_toRightOf="parent"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintVertical_bias="0.16"
        android:textColor="@android:color/black"/>


</android.support.constraint.ConstraintLayout>

```
as you can see I have created two more activities with xml file for each signin and signup


## 2. On clicking Sign In button user should provide authentication details in two ways
###  * manual login
###  * Social Login using Facebook or Google orTwitter
###  * Implement Forgot password feature
# 3. On clicking Sign Up button user
### * Should have a form to take basic information from the user.
### * Takes the user to IndexPage
# 4. IndexPage
### * Should have buttons like Go to Home Page, help, settings etc. (You can have more as  per  your  imagination  to  make  the  application  look  more  interactive  and  better) and should navigate to different pages when user click on these respective buttons