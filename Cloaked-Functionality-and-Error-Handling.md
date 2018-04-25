# Register/Login Page
* Uses Firebase authentication
* Allows the user to enter an email and password (which is saved in Firebase)
* Email cannot already exist when registering
* Password is hidden when typing
* Email must contain email syntax
* Must be a valid email and password when logging in

# Contacts Page
* Displays contacts which are stored in SQLite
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
* Sends message to contact when a contact is added
* Can reset key for each contact

# Message Page