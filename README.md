# Student-Attendance-Management-System
To develop an Android application to enter student details, mark attendance and calculate attendance percentage.

# EXPERIMENT: STUDENT ATTENDANCE MANAGEMENT SYSTEM USING ANDROID STUDIO

## 1. AIM
To design and develop an Android application using Android Studio that allows users to enter student details, mark students as Present or Absent, and calculate the attendance percentage through a user-friendly graphical interface.

## 2. SOFTWARE REQUIREMENTS
- Android Studio
- Java Programming Language
- XML Layout Editor
- Android Emulator or Android Mobile
- Android SDK

## 3. THEORY
Android Studio is an Integrated Development Environment (IDE) used to develop Android applications using Java and XML.

A Student Attendance Management System is an application used to maintain student information and record their daily attendance. It helps faculty members mark attendance and calculate the attendance percentage efficiently.

The application uses the following Android UI components:

- **EditText:** To enter student register number and name.
- **Button:** To add students and mark attendance as Present or Absent.
- **TextView:** To display student details, attendance status and attendance percentage.
- **LinearLayout:** To arrange the user interface components.
- **ScrollView:** To display multiple student records.

Java event-handling methods are used to process student details, record attendance and calculate attendance percentages.

The attendance percentage is calculated using the formula:

Attendance Percentage = (Number of Classes Attended / Total Number of Classes Conducted) × 100

For the application, the percentage can also be calculated based on the number of students marked Present out of the total students entered for a particular attendance session:

Present Percentage = (Number of Students Present / Total Number of Students) × 100

## 4. PROCEDURE
1. Open Android Studio.
2. Select New Project and choose Empty Views Activity.
3. Enter the project name as `StudentAttendance`.
4. Select Java as the programming language.
5. Design the user interface using the XML Layout Editor.
6. Add EditText fields to enter student register number and name.
7. Add a Button to add student details.
8. Add Present and Absent buttons to record attendance.
9. Add TextViews to display student details and attendance summary.
10. Open MainActivity.java and write the Java program to manage student information and attendance.
11. Use setOnClickListener() to handle button-click events.
12. Store student names and attendance status using suitable data structures.
13. Calculate the total number of students and students present.
14. Calculate the attendance percentage using the appropriate formula.
15. Display the attendance summary on the application screen.
16. Execute the application using an Android Emulator or physical Android device.
17. Enter student details, mark attendance and verify the calculated percentage.

## 5. ALGORITHM
1. Start the application.
2. Initialize the Android user interface components.
3. Accept the student register number.
4. Accept the student name.
5. Click the Add Student button.
6. Store the student details.
7. Display the student information.
8. Mark the student as Present or Absent.
9. Count the total number of students.
10. Count the number of students marked Present.
11. Calculate the attendance percentage using:

   Present Percentage = (Present Students / Total Students) × 100

12. Display the attendance summary.
13. Repeat the process for other students.
14. Stop.
## PROGRAM
# XML
```
<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <LinearLayout
        android:orientation="vertical"
        android:padding="20dp"
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

        <TextView
            android:text="@string/student_attendance_system"
            android:textSize="22sp"
            android:textStyle="bold"
            android:gravity="center"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:padding="12dp"/>

        <EditText
            android:id="@+id/etRegNo"
            android:hint="@string/hint_enter_reg_no"
            android:inputType="text"
            android:importantForAutofill="no"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>

        <EditText
            android:id="@+id/etName"
            android:hint="@string/hint_enter_student_name"
            android:inputType="textCapWords"
            android:autofillHints="personName"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>

        <Button
            android:id="@+id/btnAdd"
            android:text="@string/btn_add_student"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>

        <TextView
            android:id="@+id/tvSummary"
            android:text="@string/summary_default"
            android:textSize="17sp"
            android:textStyle="bold"
            android:padding="12dp"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>

        <TextView
            android:text="@string/student_attendance_list"
            android:textSize="18sp"
            android:textStyle="bold"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>

        <LinearLayout
            android:id="@+id/studentContainer"
            android:orientation="vertical"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"/>

    </LinearLayout>
</ScrollView>
```
# MAIN ACTIVITY
```
package com.example.studentattendance;

import android.os.Bundle;
import android.view.ViewGroup;
import android.widget.Button;
import android.widget.EditText;
import android.widget.LinearLayout;
import android.widget.TextView;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;

import java.util.ArrayList;
import java.util.Locale;

public class MainActivity extends AppCompatActivity {

    private EditText etRegNo;
    private EditText etName;
    private TextView tvSummary;
    private LinearLayout studentContainer;

    private final ArrayList<String> studentNames = new ArrayList<>();
    private final ArrayList<Boolean> attendance = new ArrayList<>();

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        etRegNo = findViewById(R.id.etRegNo);
        etName = findViewById(R.id.etName);
        Button btnAdd = findViewById(R.id.btnAdd);
        tvSummary = findViewById(R.id.tvSummary);
        studentContainer = findViewById(R.id.studentContainer);

        btnAdd.setOnClickListener(v -> addStudent());
    }

    private void addStudent() {
        String reg = etRegNo.getText().toString().trim();
        String name = etName.getText().toString().trim();

        if (reg.isEmpty() || name.isEmpty()) {
            Toast.makeText(this, getString(R.string.toast_fill_details), Toast.LENGTH_SHORT).show();
            return;
        }

        if (studentNames.contains(reg)) {
            Toast.makeText(this, getString(R.string.toast_reg_exists), Toast.LENGTH_SHORT).show();
            return;
        }

        studentNames.add(reg);
        attendance.add(false);

        LinearLayout row = new LinearLayout(this);
        row.setOrientation(LinearLayout.VERTICAL);
        row.setPadding(16, 16, 16, 16);
        LinearLayout.LayoutParams rowParams = new LinearLayout.LayoutParams(
                ViewGroup.LayoutParams.MATCH_PARENT,
                ViewGroup.LayoutParams.WRAP_CONTENT
        );
        rowParams.setMargins(0, 0, 0, 16);
        row.setLayoutParams(rowParams);

        TextView student = new TextView(this);
        student.setText(getString(R.string.student_item_format, reg, name));
        student.setTextSize(17);
        student.setPadding(0, 0, 0, 8);

        LinearLayout buttons = new LinearLayout(this);
        buttons.setOrientation(LinearLayout.HORIZONTAL);
        buttons.setLayoutParams(new LinearLayout.LayoutParams(
                ViewGroup.LayoutParams.MATCH_PARENT,
                ViewGroup.LayoutParams.WRAP_CONTENT
        ));

        Button presentBtn = new Button(this);
        presentBtn.setText(getString(R.string.btn_present));

        Button absentBtn = new Button(this);
        absentBtn.setText(getString(R.string.btn_absent));

        LinearLayout.LayoutParams btnParams = new LinearLayout.LayoutParams(
                0,
                ViewGroup.LayoutParams.WRAP_CONTENT,
                1.0f
        );
        btnParams.setMargins(4, 4, 4, 4);

        buttons.addView(presentBtn, btnParams);
        buttons.addView(absentBtn, btnParams);

        row.addView(student);
        row.addView(buttons);

        studentContainer.addView(row);

        final int index = attendance.size() - 1;

        presentBtn.setOnClickListener(v -> {
            attendance.set(index, true);
            updateSummary();
            Toast.makeText(this, getString(R.string.toast_marked_present, name), Toast.LENGTH_SHORT).show();
        });

        absentBtn.setOnClickListener(v -> {
            attendance.set(index, false);
            updateSummary();
            Toast.makeText(this, getString(R.string.toast_marked_absent, name), Toast.LENGTH_SHORT).show();
        });

        etRegNo.setText("");
        etName.setText("");

        updateSummary();
    }

    private void updateSummary() {
        int total = attendance.size();
        int countPresent = 0;

        for (boolean status : attendance) {
            if (status) {
                countPresent++;
            }
        }

        double percentage = total == 0 ? 0 : (countPresent * 100.0) / total;

        tvSummary.setText(String.format(Locale.US, getString(R.string.summary_format), total, countPresent, percentage));
    }
}
```
## 6. OUTPUT

<img width="343" height="729" alt="image" src="https://github.com/user-attachments/assets/7ea50697-0bd8-4992-999b-96473f84e73f" />

## 7. APPLICATION FEATURES
- User-friendly graphical interface.
- Add student register numbers and names.
- Mark students as Present or Absent.
- Display student attendance details.
- Calculate present and absent counts.
- Calculate attendance percentage automatically.
- Support multiple student entries.
- Validate student information before adding records.

## 8. RESULT
Thus, the Student Attendance Management System Android application was successfully designed and developed using Android Studio with Java and XML. The application allows users to enter student details, mark attendance as Present or Absent, and calculate the attendance percentage successfully.

## 9. CONCLUSION
The experiment provides practical knowledge of Android application development, XML-based user interface design, Java programming, event handling, data management and percentage calculations using Android Studio.
