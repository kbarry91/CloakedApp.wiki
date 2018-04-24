# User Authentication 
In order to add an extra level of privacy, to validate a user we used Android Studios Firebase Authentication service. When the app is ran a log-in page is launched prompting the user for an email address and password. If the user is not registered a simple option to register is available, this only requires an email address and password as to stay on track with the project aim of holding as little data as possible. Log in details are stored on the Firebase server so the a user can be verified.  

```
     mAuth.signInWithEmailAndPassword(email, password)
                .addOnCompleteListener(this, new OnCompleteListener<AuthResult>() {
                    @Override
                    public void onComplete(@NonNull Task<AuthResult> task) {
                        if (task.isSuccessful()) {
                            // Sign in success, update UI with the signed-in user's information
                            Log.d(TAG, "signInWithEmail:success");
                            showProgress(false);
                            FirebaseUser user = mAuth.getCurrentUser();

                            // display success
                            Toast.makeText(LoginActivity.this, "Log in Success", Toast.LENGTH_SHORT).show();

                            // navigate user to MainActivity
                            Intent s = new Intent(getApplicationContext(), ContactsMainActivity.class);
                            startActivity(s);
                            user = mAuth.getCurrentUser();
                            //     updateUI(user);
                        } else {
                            // If sign in fails, display a message to the user.
                            Log.w(TAG, "signInWithEmail:failure", task.getException());
                            showProgress(false);
                            // display unsuccessful
                            Toast.makeText(LoginActivity.this, "Log in unsuccessful", Toast.LENGTH_SHORT).show();
                            //         Toast.LENGTH_SHORT).show();
                            // updateUI(null);
                        }
                    }
                });
```

# Recyclable View and Adapters
To create the message and contact lists, [Recylable Views](https://developer.android.com/guide/topics/ui/layout/recyclerview.html) and Adapters were implemented. Recyclable views allow lists of objects and views to be displayed dynamically in the UI layout. Different XML layouts were used to define how each object in the list should be displayed eg. for the message list item_message_received.xml and  `item_message_sent.xml` are layouts to define how a sent or received message is displayed. The method  `onBindViewHolder()` checks the message object in the list to determine what view to be attached. Extending RecyclerView.Adapter also allowed us to add functionality to the object lists such as clicking on a particular message to display a menu that allows that exact chosen object be passed to other methods.

# SMS (SMSManager)
The `SmsManager` object from the `java.lang.Object.android.telephony.SmsManager` packages manages SMS operations such as sending data, text, and pdu SMS message. SMSmanager was crucial to this project as messages are sent when a user decides to invite a user to the app,to set a Cloaked Key, to reset a Cloaked key and to send a Cloaked message

# Toast Notifications
Toast notifications allow small informative messages to be displayed periodically to give the user information. Toast's were implemented in many parts of the program such as when a message was delivered, when a key is set, login success/failure and when a contact is added , to name but a few.
 
# Permissions
The purpose of a permission is to protect the privacy of an Android user. Android apps must request permission to access sensitive user data (such as contacts and SMS), as well as certain system features (such as camera and internet). 
Before Android API level 4 all permissions were automatically prompted when using a service that required a permission. On new versions as a user can turn off permissions in settings on their device each time a service is used the permission must be validated to ensure it hasn't been removed. 

# SQL Lite
SQL lite is a relational database management system  that can be embedded in an Android application. This allows the storage of tables of data and is implemented in this application to store contact details locally. Its functionality is basic but simple allow CREATE,DELETE,ADD and UPDATE functions.



