# Ways to Run the Application
The requirements to run this application is either run it via an Android Mobile Device with an [API level higher than 4.1 and an SDK version between 16 and 26](https://developer.android.com/about/versions/android-4.1.html), or run it on an Android emulator on your desktop.

# SDK & API Version
We decided to make this application available to a wide number of android devices, which made is backwards compatible. The reason we done this, was to allow most users to access the application. This was done by editing a file within the application itself, called 'app', which is part of the gradle build within Android Studio. We also had to monitor our design constantly to ensure we did not use libraries that effected the running of the program on lower APIs.

# Emulator
If you decide to run this on an emulator on your desktop, you must install Android Studio.See our [Developer Guide](https://github.com/kbarry91/CloakedApp/wiki/Developer-Guide) for full instrucions. Android Studio allows you to create an emulator, to do this:

Open an Android Studio project and click "**Run**", when the Dialogue box appears, click "**Create New Virtual Device**".

The Android Emulator has additional requirements beyond the basic system requirements for Android Studio:

* SDK Tools 25.0.10 or higher
* 64-bit processor
* Windows: CPU with UG (unrestricted guest) support
* HAXM 6.2.1 or later

The Android Emulator doesn't include virtual hardware for the following:

* Bluetooth
* NFC
* SD card insert/eject
* Device-attached headphones
* USB

More information on the emulator can be found [here](https://developer.android.com/studio/run/emulator.html).

# APK
To access all features of this application, you can download the APK we built via Android Studio, all you have to do is:

Download the file, and drag and drop it onto your Android Mobile Device.

APK: [CLICK HERE TO GET CLOAKED](https://github.com/kbarry91/CloakedApp/raw/master/Cloaked.apk)

This will allow you to use the application how it was intended to use. For example, you can use the messaging service, along with creating & deleting contacts.