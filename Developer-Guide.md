These instructions will get you a copy of the project up and running on your local machine for development and testing purposes.

# Downloading Android Studio
Firstly You must download The Android Studio IDE click [download](https://developer.android.com/studio/index.html).
Next Launch the .exe file and follow the instructions

# Open The Project in Android Studio

#### Using the zip file
- Go to (https://github.com/kbarry91/CloakedApp.git)
- Select to *Download Zip*
- Unzip the full folder
- Open Android Studio
- Navigate to 
> File > Open >
- Select the unzipped solution

#### Alternatively using GIT
- Ensure Git is installed [Download Git](https://git-scm.com/downloads)
- Set up a git repository
- Create Blank Directory
- Navigate to directory of project in CMD
>Git init
>Git remote add origin https://github.com/kbarry91/CloakedApp.git
>Git pull origin master

# Enable developer mode on your android device

- In device settings menu scroll down to "About phone" Tap it.
- Scroll down to "Build number" 
- Tap it seven  times. After the third tap, a dialog appears that says you're four taps away from being a developer. Continue tapping and developer options will be unlocked.
- In developer options select "Allow USB debugging"

# Debugging the application

- Connect Device to PC using a USB data cable
- In Android Studio click "Run"
- Select your device from the list
- The app will now download onto your device
- Once downloaded the app will launch on your device
- Select logcat in the bottom task bar to view to processes the device is now performing.
 