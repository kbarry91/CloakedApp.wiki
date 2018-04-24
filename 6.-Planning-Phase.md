# Design Process

Before we began this project, we created numerous layout diagrams. This changed constantly over the course of the project. We used github to track our changes, and what we plan do to next. This was done using githubs "Projects" section.

## Register & Login

When we started the project, we decided to use Firebase's authentication for the login & signup. This did not change throughout the build of our application. We wanted each user to have their own login details. For this, we needed to have a register page for if a new user wanted to sign up.

We initially went with having each new user supply quite a lot of personal information, such as First Name, Last Name, Mobile Number, Email address and a Password. We decided that this was too much information, and that it was not needed. We narrowed down the Register to just an Email address and Password. This was done as we did not want to store to much of the users personal information for security reasons.

## Contacts (Main Page)

When designing the Main Page of the application, we started with having the Main Page split up into [Fragments](https://developer.android.com/guide/components/fragments.html). We reverted from using Fragments as it gave us limited functionality.
See image below of what a Fragment looks like:

<img src="https://i.imgur.com/VsLklvP.png" title="source: imgur.com" height =500/>

Our plan for the Main Page was to be the first page opened when the user successfully logged in. We wanted to display the list of Contacts (or lack there of) the user has. We initially planned to do this using Android's [Shared Preferences](https://developer.android.com/training/data-storage/shared-preferences.html). We promptly dropped that idea as we figured out that Shared Preferences is used to save users preferences. For example, it would be used for 'toggle' options, such as turning on/off sound. This turned us towards using SQLite.

## Messages
When deciding how to send / receive message, we initially wanted to implement an instant messaging service. This turned out to be extremely difficult, as we found out through weeks of trial and error. We could not achieve this, so we decided to explore other avenues of sending a receiving messages. This brought us to using the Mobile Device's built in SMS system.

We wanted to display more information than just the sent and received messages. This is why we incorporated displaying the time and date stamp of each message, along with displaying a 'user' icon for each message. We wanted it it to be clear to the user which message s/he sent or received, this is how we came to the current layout as seen in the image below:

<img src="https://i.imgur.com/kQ5dRFn.png" title="source: imgur.com" height =500/>

## Hidden Messages

The main feature of our application was that we wanted it to send (and read) 'hidden' messages, which the common user cannot read unless they have the set key, and we wanted each Contact to have a different key. This gave us a number of issues, such as 'what if the user forgets the key'. We overcame this by allowing the user to reset the key.

We did not want the messages to be read by any person(s) unless they knew the key, that is why we came up with the idea to have every message to be encrypted, and for the key to be entered everytime a message is to be viewed. We initially started to do this via AES encryption, but decided against this as we wanted to show our coding capabilities by using our 'own' encryption method by creating a Porta Cipher.