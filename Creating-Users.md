## Requirements

### User Story
A visitor to the site submits their email address to sign up. They recieve an email at the address given. Clicking a link in the email opens a form where they can enter their name and a password to create an account. They are then registered and logged into the site.

### Technical Requirements (Front End)
* Form to submit email address
* Email with link to sign up
* Form to enter name and password

### Technical Requirements (Back End)
* Model to store email of interested visitors
* Email generation and delivery
* Saving user and generating personal db

    restoreUserFromSession () {
        getUser()
        getCouchUserDBAccessFromUserModel()
    }
    createUser () {
        createCouchUser()
        createCouchUserDB()
        saveCouchUserUBAccessToUserModel()
    }
