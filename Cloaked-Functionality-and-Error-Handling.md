# Register/Login Page
* Uses Firebase authentication
* Allows the user to enter an email and password (which is saved in Firebase)
* Email cannot already exist when registering
* Password is hidden when typing
* Email must contain email syntax
* Must be a valid email and password when logging in

# Contacts Page
* Displays contacts which are stored locally in SQLite
* Contacts with Red background do not have a key set
* Contacts with Green background have a key set
* Can add & delete contact
* Contacts are held in a recycler view
* Contacts number cannot be entered more than once
* Contact number must be a number, not a string
* Contact name cannot be empty
* Can view contacts details
* Contact page contains a drawer view
* Automatically adds the country code when the mobile number is added to the database
* Toast notifications for every user action
* Sends message to contact t invite them to **Cloaked** when a contact is added(this will change to app store link).
* Can reset key for each contact.

# Message Page
* The page header contains the Contacts name.
* A message list view for the chosen contact is dynamically populated and brought to view.
* All messages are encrypted and not readable
* Sent Messages appear to the right and are timestamped. 
* Received messages appear to the left with contact number,timestamp and user icon.
* On loading the message page, Cloaked checks to see if the contact has received a new key request.
* If a key request is found it is decrypted and a pop up dialog will show to accept/refuse the new key.
* Clicking on a message pops a message with a decrypt option, Entering the valid key shows the original decrypted message that disappears as soon as the user clicks "OK".
* A message cannot be sent if a Cloaked key is not set, if the user tries a pop up option will allow a new key to be set.
* The footer contains a text area and send button.
* Sending a encrypted cloaked message is as simple as entering a message ,click send and enter a key.
* Broadcast Receivers allow toast notifications to be displayed with delivery report

# Cloaked Key
* No messages can be sent until set.
* Used to encrypt/decrypt messages.
* A user to user key that is only valid after both users accept.
* Key request are sent through multiple cipher methods and converted to different values.(even if an intrude has hack skills unless the exact sequence is followed it cannot be cracked)
* A key can be easily reset by clicking on the contact key reset option.
