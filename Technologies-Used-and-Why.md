# Android Studio

We used Android Studio for developing the application, as it is the main IDE recommended for build Android Applications. It allows the developer to edit the Java files and XML files simultaneously. It allowed us to build aspects of the project, such as the APK, with ease. Android Studio uses the quick growing Gradle build system that is integrated into the IDE, and Gradle is really a great tool for developing the application.

Android studio allows you to view the UI while editing the XML file. This saves a lot of time and effort as you do not have to run the application everytime you make a slight change to the XML file.

To download Android studio, click the following link:
[Android Studio Download](https://developer.android.com/studio/index.html)

# Firebase
We used Firebase to hold the users details for the login and signup options in our application. Firebase is integrated into Android Studio, this allows for easy implementation. Firebase's real-time database provided us with the ability to save, retrieve and sync our data with our NoSQL cloud database. We used Firebase to store the users authentication details, which contains little personal information (only email & password), as we did not want to compromise our users personal information, such as a mobile number. This makes our application more secure for the user.
How we added Firebase to our project: [Firebase with Android Studio](https://firebase.google.com/docs/android/setup)


# SQLite
To store the main bulk of our users information, we used SQLite. SQLite is the database used to store data when using Android. This data is stored on the users phone at all times, and is not stored on a cloud service. This gives us more security over the users information. We stored the users Contacts in this database. SQLite is a relational database management system. It is a software library that implements a self-contained, serverless, zero-configuration, transactional SQL database engine. SQLite is the most widely deployed SQL database engine in the world.

# Java & XML
We used the Java language to develop our back-end code. There is numerous languages used to develop an Android application, such as Kotlin or C++. We chose Java as this is the language we both were most familiar with. It is also the most commonly used coding language across the world. Java is a general-purpose computer-programming language that is concurrent, class-based, object-oriented, and specifically designed to have as few implementation dependencies as possible.

We used XML to create our Android Layouts. Android provides a straightforward XML vocabulary that corresponds to the View classes and subclasses. XML in Android ties in with the Java code to display certain Layouts. For Example:

```
 public void onCreate(Bundle savedInstanceState) {

    super.onCreate(savedInstanceState);

    setContentView(R.layout.main_layout);

} 
```
# REFERENCES FOR ANOTHER WIKI PAGE!!!!!
Here is a comprehensive list of resources and references used for learning and development.

*  [Layout Inflater](https://developer.android.com/reference/android/view/LayoutInflater.html)
* [Data passing fragment to Activity](https://www.camposha.info/source/android-data-passing-fragment-activity-via-intent/)
* [Recycle View To generate list views](https://developer.android.com/reference/android/support/v7/widget/RecyclerView.html)
* [Create lists with Recycler Views](https://developer.android.com/guide/topics/ui/layout/recyclerview.html#java)
* [Using Androids SMS service](https://www.codeproject.com/Articles/1044639/Android-Java-How-To-Send-SMS-Receive-SMS-Get-SMS-M)