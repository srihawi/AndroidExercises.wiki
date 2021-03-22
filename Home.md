In this exercise we will create a Calculator Android App This is a simple calculator with limited functionality.

# **Let&#39;s get started with our calculator android App:**

# **Step-1**

- Open your Android Studio
- Click on Start a New Android Studio Project.
- Give your Application Name SimpleCalculator and leave other fields blank as it is, then click NEXT.

![](RackMultipart20210322-4-1ugdbfo_html_17a9f8f18b67e25.png)

# **Step-2**

- Select the Empty Activity and click NEXT.
- Select the Minimum SDK below based on the target devices
- Leave the activity name MainActivity as it is and leave everything as it is. Click Finish.

![](RackMultipart20210322-4-1ugdbfo_html_ce760beec2ae9674.png)

# **Step-3**

- After clicking Finish, it takes around around ~2 minutes to build Activity and files.
- Here is a final project structure for your application.

![](RackMultipart20210322-4-1ugdbfo_html_f558e6ba433f09c7.png)

# **Step-4**

- Now we have to add our Java code in our MainActivity.java file.
- package com.example.simplecalculator;

 import androidx.appcompat.app.AppCompatActivity;

 import android.os.Bundle;
 import android.view.View;
 import android.widget.Button;
 import android.widget.EditText;

 public class MainActivity extends AppCompatActivity {

 Button button0, button1, button2, button3, button4, button5, button6,
button7, button8, button9, buttonAdd, buttonSub, buttonDivision,
buttonMul, button10, buttonC, buttonEqual;
EditText resultEditText;

 float mValueOne, mValueTwo;

 boolean calcAction, calcSub, calcMult, calcDiv;

@Override
protected void onCreate(Bundle savedInstanceState) {
super.onCreate(savedInstanceState);
setContentView(R.layout._activity\_main_);

button0 = (Button) findViewById(R.id._button0_);
button1 = (Button) findViewById(R.id._button1_);
button2 = (Button) findViewById(R.id._button2_);
button3 = (Button) findViewById(R.id._button3_);
button4 = (Button) findViewById(R.id._button4_);
button5 = (Button) findViewById(R.id._button5_);
button6 = (Button) findViewById(R.id._button6_);
button7 = (Button) findViewById(R.id._button7_);
button8 = (Button) findViewById(R.id._button8_);
button9 = (Button) findViewById(R.id._button9_);
button10 = (Button) findViewById(R.id._button10_);
buttonAdd = (Button) findViewById(R.id._buttonadd_);
buttonSub = (Button) findViewById(R.id._buttonsub_);
buttonMul = (Button) findViewById(R.id._buttonmul_);
buttonDivision = (Button) findViewById(R.id._buttondiv_);
buttonC = (Button) findViewById(R.id._buttonC_);
buttonEqual = (Button) findViewById(R.id._buttoneql_);
resultEditText = (EditText) findViewById(R.id._edt1_);


button1.setOnClickListener(new View.OnClickListener() {
@Override
public void onClick(View v) {
resultEditText.setText(resultEditText.getText() + &quot;1&quot;);
}
 });

button2.setOnClickListener(new View.OnClickListener() {
@Override
public void onClick(View v) {
resultEditText.setText(resultEditText.getText() + &quot;2&quot;);
}
 });

button3.setOnClickListener(new View.OnClickListener() {
@Override
public void onClick(View v) {
resultEditText.setText(resultEditText.getText() + &quot;3&quot;);
}
 });

button4.setOnClickListener(new View.OnClickListener() {
@Override
public void onClick(View v) {
resultEditText.setText(resultEditText.getText() + &quot;4&quot;);
}
 });

button5.setOnClickListener(new View.OnClickListener() {
@Override
public void onClick(View v) {
resultEditText.setText(resultEditText.getText() + &quot;5&quot;);
}
 });

button6.setOnClickListener(new View.OnClickListener() {
@Override
public void onClick(View v) {
resultEditText.setText(resultEditText.getText() + &quot;6&quot;);
}
 });

button7.setOnClickListener(new View.OnClickListener() {
@Override
public void onClick(View v) {
resultEditText.setText(resultEditText.getText() + &quot;7&quot;);
}
 });

button8.setOnClickListener(new View.OnClickListener() {
@Override
public void onClick(View v) {
resultEditText.setText(resultEditText.getText() + &quot;8&quot;);
}
 });

button9.setOnClickListener(new View.OnClickListener() {
@Override
public void onClick(View v) {
resultEditText.setText(resultEditText.getText() + &quot;9&quot;);
}
 });

button0.setOnClickListener(new View.OnClickListener() {
@Override
public void onClick(View v) {
resultEditText.setText(resultEditText.getText() + &quot;0&quot;);
}
 });

buttonAdd.setOnClickListener(new View.OnClickListener() {
@Override
public void onClick(View v) {

if (resultEditText == null) {
resultEditText.setText(&quot;&quot;);
} else {
mValueOne = Float._parseFloat_(resultEditText.getText() + &quot;&quot;);
calcAction = true;
resultEditText.setText(null);
}
 }
 });

buttonSub.setOnClickListener(new View.OnClickListener() {
@Override
public void onClick(View v) {
mValueOne = Float._parseFloat_(resultEditText.getText() + &quot;&quot;);
calcSub = true;
resultEditText.setText(null);
}
 });

buttonMul.setOnClickListener(new View.OnClickListener() {
@Override
public void onClick(View v) {
mValueOne = Float._parseFloat_(resultEditText.getText() + &quot;&quot;);
calcMult = true;
resultEditText.setText(null);
}
 });

buttonDivision.setOnClickListener(new View.OnClickListener() {
@Override
public void onClick(View v) {
mValueOne = Float._parseFloat_(resultEditText.getText() + &quot;&quot;);
calcDiv = true;
resultEditText.setText(null);
}
 });

buttonEqual.setOnClickListener(new View.OnClickListener() {
@Override
public void onClick(View v) {
mValueTwo = Float._parseFloat_(resultEditText.getText() + &quot;&quot;);

 if (calcAction == true) {
resultEditText.setText(mValueOne + mValueTwo + &quot;&quot;);
calcAction = false;
}

if (calcSub == true) {
resultEditText.setText(mValueOne - mValueTwo + &quot;&quot;);
calcSub = false;
}

if (calcMult == true) {
resultEditText.setText(mValueOne \* mValueTwo + &quot;&quot;);
calcMult = false;
}

if (calcDiv == true) {
resultEditText.setText(mValueOne / mValueTwo + &quot;&quot;);
calcDiv = false;
}
 }
 });

buttonC.setOnClickListener(new View.OnClickListener() {
@Override
public void onClick(View v) {
resultEditText.setText(&quot;&quot;);
}
 });

button10.setOnClickListener(new View.OnClickListener() {
@Override
public void onClick(View v) {
resultEditText.setText(resultEditText.getText() + &quot;.&quot;);
}
 });

}
 }

Below is the layout file, with help to design front end for the calculator:

| \&lt;?xml version=&quot;1.0&quot; encoding=&quot;utf-8&quot;?\&gt;
 \&lt;RelativeLayout xmlns:android=&quot;http://schemas.android.com/apk/res/android&quot;
xmlns:tools=&quot;http://schemas.android.com/tools&quot;
android:id=&quot;@+id/relative1&quot;
android:layout\_width=&quot;match\_parent&quot;
android:layout\_height=&quot;match\_parent&quot;
tools:context=&quot;.MainActivity&quot;\&gt;

 \&lt;EditText
android:id=&quot;@+id/edt1&quot;
android:layout\_width=&quot;match\_parent&quot;
android:layout\_height=&quot;wrap\_content&quot; /\&gt;


 \&lt;Button
android:id=&quot;@+id/button1&quot;
style=&quot;?android:attr/buttonStyleSmall&quot;
android:layout\_width=&quot;wrap\_content&quot;
android:layout\_height=&quot;wrap\_content&quot;
android:layout\_alignEnd=&quot;@+id/button4&quot;
android:layout\_alignRight=&quot;@+id/button4&quot;
android:layout\_below=&quot;@+id/edt1&quot;
android:layout\_marginTop=&quot;94dp&quot;
android:text=&quot;1&quot; /\&gt;

 \&lt;Button
android:id=&quot;@+id/button2&quot;
style=&quot;?android:attr/buttonStyleSmall&quot;
android:layout\_width=&quot;wrap\_content&quot;
android:layout\_height=&quot;wrap\_content&quot;
android:layout\_alignTop=&quot;@+id/button1&quot;
android:layout\_toLeftOf=&quot;@+id/button3&quot;
android:layout\_toStartOf=&quot;@+id/button3&quot;
android:text=&quot;2&quot; /\&gt;

 \&lt;Button
android:id=&quot;@+id/button3&quot;
style=&quot;?android:attr/buttonStyleSmall&quot;
android:layout\_width=&quot;wrap\_content&quot;
android:layout\_height=&quot;wrap\_content&quot;
android:layout\_alignTop=&quot;@+id/button2&quot;
android:layout\_centerHorizontal=&quot;true&quot;
android:text=&quot;3&quot; /\&gt;

 \&lt;Button
android:id=&quot;@+id/button4&quot;
style=&quot;?android:attr/buttonStyleSmall&quot;
android:layout\_width=&quot;wrap\_content&quot;
android:layout\_height=&quot;wrap\_content&quot;
android:layout\_below=&quot;@+id/button1&quot;
android:layout\_toLeftOf=&quot;@+id/button2&quot;
android:text=&quot;4&quot; /\&gt;

 \&lt;Button
android:id=&quot;@+id/button5&quot;
style=&quot;?android:attr/buttonStyleSmall&quot;
android:layout\_width=&quot;wrap\_content&quot;
android:layout\_height=&quot;wrap\_content&quot;
android:layout\_alignBottom=&quot;@+id/button4&quot;
android:layout\_alignLeft=&quot;@+id/button2&quot;
android:layout\_alignStart=&quot;@+id/button2&quot;
android:text=&quot;5&quot; /\&gt;

 \&lt;Button
android:id=&quot;@+id/button6&quot;
style=&quot;?android:attr/buttonStyleSmall&quot;
android:layout\_width=&quot;wrap\_content&quot;
android:layout\_height=&quot;wrap\_content&quot;
android:layout\_alignLeft=&quot;@+id/button3&quot;
android:layout\_alignStart=&quot;@+id/button3&quot;
android:layout\_below=&quot;@+id/button3&quot;
android:text=&quot;6&quot; /\&gt;

 \&lt;Button
android:id=&quot;@+id/button7&quot;
style=&quot;?android:attr/buttonStyleSmall&quot;
android:layout\_width=&quot;wrap\_content&quot;
android:layout\_height=&quot;wrap\_content&quot;
android:layout\_below=&quot;@+id/button4&quot;
android:layout\_toLeftOf=&quot;@+id/button2&quot;
android:text=&quot;7&quot; /\&gt;

 \&lt;Button
android:id=&quot;@+id/button8&quot;
style=&quot;?android:attr/buttonStyleSmall&quot;
android:layout\_width=&quot;wrap\_content&quot;
android:layout\_height=&quot;wrap\_content&quot;
android:layout\_alignLeft=&quot;@+id/button5&quot;
android:layout\_alignStart=&quot;@+id/button5&quot;
android:layout\_below=&quot;@+id/button5&quot;
android:text=&quot;8&quot; /\&gt;

 \&lt;Button
android:id=&quot;@+id/button9&quot;
style=&quot;?android:attr/buttonStyleSmall&quot;
android:layout\_width=&quot;wrap\_content&quot;
android:layout\_height=&quot;wrap\_content&quot;
android:layout\_alignLeft=&quot;@+id/button6&quot;
android:layout\_alignStart=&quot;@+id/button6&quot;
android:layout\_below=&quot;@+id/button6&quot;
android:text=&quot;9&quot; /\&gt;

 \&lt;Button
android:id=&quot;@+id/buttonadd&quot;
style=&quot;?android:attr/buttonStyleSmall&quot;
android:layout\_width=&quot;wrap\_content&quot;
android:layout\_height=&quot;wrap\_content&quot;
android:layout\_alignEnd=&quot;@+id/edt1&quot;
android:layout\_alignRight=&quot;@+id/edt1&quot;
android:layout\_alignTop=&quot;@+id/button3&quot;
android:layout\_marginLeft=&quot;46dp&quot;
android:layout\_marginStart=&quot;46dp&quot;
android:layout\_toRightOf=&quot;@+id/button3&quot;
android:text=&quot;+&quot; /\&gt;

 \&lt;Button
android:id=&quot;@+id/buttonsub&quot;
style=&quot;?android:attr/buttonStyleSmall&quot;
android:layout\_width=&quot;wrap\_content&quot;
android:layout\_height=&quot;wrap\_content&quot;
android:layout\_alignEnd=&quot;@+id/buttonadd&quot;
android:layout\_alignLeft=&quot;@+id/buttonadd&quot;
android:layout\_alignRight=&quot;@+id/buttonadd&quot;
android:layout\_alignStart=&quot;@+id/buttonadd&quot;
android:layout\_below=&quot;@+id/buttonadd&quot;
android:text=&quot;-&quot; /\&gt;

 \&lt;Button
android:id=&quot;@+id/buttonmul&quot;
style=&quot;?android:attr/buttonStyleSmall&quot;
android:layout\_width=&quot;wrap\_content&quot;
android:layout\_height=&quot;wrap\_content&quot;
android:layout\_alignLeft=&quot;@+id/buttonsub&quot;
android:layout\_alignParentEnd=&quot;true&quot;
android:layout\_alignParentRight=&quot;true&quot;
android:layout\_alignStart=&quot;@+id/buttonsub&quot;
android:layout\_below=&quot;@+id/buttonsub&quot;
android:text=&quot;\*&quot; /\&gt;

 \&lt;Button
android:id=&quot;@+id/button10&quot;
style=&quot;?android:attr/buttonStyleSmall&quot;
android:layout\_width=&quot;wrap\_content&quot;
android:layout\_height=&quot;wrap\_content&quot;
android:layout\_below=&quot;@+id/button7&quot;
android:layout\_toLeftOf=&quot;@+id/button2&quot;
android:text=&quot;.&quot; /\&gt;

 \&lt;Button
android:id=&quot;@+id/button0&quot;
style=&quot;?android:attr/buttonStyleSmall&quot;
android:layout\_width=&quot;wrap\_content&quot;
android:layout\_height=&quot;wrap\_content&quot;
android:layout\_alignLeft=&quot;@+id/button8&quot;
android:layout\_alignStart=&quot;@+id/button8&quot;
android:layout\_below=&quot;@+id/button8&quot;
android:text=&quot;0&quot; /\&gt;

 \&lt;Button
android:id=&quot;@+id/buttonC&quot;
style=&quot;?android:attr/buttonStyleSmall&quot;
android:layout\_width=&quot;wrap\_content&quot;
android:layout\_height=&quot;wrap\_content&quot;
android:layout\_alignLeft=&quot;@+id/button9&quot;
android:layout\_alignStart=&quot;@+id/button9&quot;
android:layout\_below=&quot;@+id/button9&quot;
android:text=&quot;C&quot; /\&gt;

 \&lt;Button
android:id=&quot;@+id/buttondiv&quot;
style=&quot;?android:attr/buttonStyleSmall&quot;
android:layout\_width=&quot;wrap\_content&quot;
android:layout\_height=&quot;wrap\_content&quot;
android:layout\_alignEnd=&quot;@+id/buttonmul&quot;
android:layout\_alignLeft=&quot;@+id/buttonmul&quot;
android:layout\_alignRight=&quot;@+id/buttonmul&quot;
android:layout\_alignStart=&quot;@+id/buttonmul&quot;
android:layout\_below=&quot;@+id/buttonmul&quot;
android:text=&quot;/&quot; /\&gt;

 \&lt;Button
android:id=&quot;@+id/buttoneql&quot;
android:layout\_width=&quot;wrap\_content&quot;
android:layout\_height=&quot;wrap\_content&quot;
android:layout\_alignEnd=&quot;@+id/buttondiv&quot;
android:layout\_alignLeft=&quot;@+id/button10&quot;
android:layout\_alignRight=&quot;@+id/buttondiv&quot;
android:layout\_alignStart=&quot;@+id/button10&quot;
android:layout\_below=&quot;@+id/button0&quot;
android:layout\_marginTop=&quot;37dp&quot;
android:text=&quot;=&quot; /\&gt;

 \&lt;/RelativeLayout\&gt;
 |
| --- |

Now, all things should works fine and we are ready to run our calculator android app. You can run the app using your mobile device or an emulator.

# **Running our Calculator Android App**

- Click on Android device manager. After selecting your custom device in Android device manager window, click START.
- Click on Run button.
- Choose Your device or emulator and click OK.
- Now you can see calculator android app running.

Congratulations!! If you have followed all steps and reach this point means you have followed all the steps correctly and your Calculator android app is up and running fine.