# Testing my final project

## Available users

(username/password)

admin/admin

alice/alice

bob/bob

charlie/charlie

dan/dan

kate/kate

margaret/margaret

yoanna/yoanna

po/po

michael/michael

## A useful note
If you would like to create an admin user through the UI, you will be able to, but would need to use a secret string. The secret is: c6dai!@~idau9438kj9383480fakofDGogp#

## Testing my application
### A user related to another user
1. Log in as alice
2. Check to see that she is not currently sharing any goals with dan
3. Click on "Show all goals"
4. Click on "Commuting with other people"
5. Click the link "Share" next to the name "Daniel McGrekovich : dan"
6. Go back to alice's profile and confirm that she is now related to dan as a user she shares a goal with
7. Optional: log in to dan's profile and confirm that alice appears on his list too

### A user searches for list of domain objects that match a criteria
1. Log in as any user
2. Click on "Show all goals"
3. Type in an ecological problem that could be created by climate change (the problem has to be in CAPS, and is one of
the categories available through the Search API functionality. Type for example: Drought)
4. Click on the search button
5. The list of available goals will be reduced to only these goals that affect this specific area
6. Click on the cross button to delete your search and the list will go back to its original content

### A user views details of a particular domain object listed in the search results
1. Log in as any user
2. Click on "Show all goals"
3. Type in an ecological problem that could be created by climate change (the problem has to be in CAPS, and is one of
the categories available through the Search API functionality. Type for example: Drought)
4. Click on the search button
5. The list of available goals will be reduced to only these goals that affect this specific area
6. Click on any of the goals from the reduced list

### A user views all domain objects related to the user
1. Log in as any user
2. Click on "My goals"
3. You will see a list of goals that the user has committed to

### A user views all other users related to the user
**Option 1**
1. Log in as any user
2. On the Profile page, you will see a section called "You are sharing commitments with". Under this row, all users you are sharing commitments with will be listed

**Option 2**
1. Log in as any user
2. Click on "Users I am sharing with"
3. You will see a detailed list of users you are sharing commitments with
4. You will be able to search the list by username
5. The lists contents and length will change dynamically
6. You will be able to click on any user and see their public profile
7. Depending on whether the user has selected whether to share their email and commitments, you will or you will not be able to see them

### A user related to a domain object
**Option 1**
1. Log in as any user
2. On the Profile page, you will see a section called "Commitments". Under this row, all goals you have committed to will be listed

**Option 2**
1. Log in as any user
2. Click on "My goals"
3. You will see a detailed list of goals you have committed to
4. You will be able to click on any goal and see detailed information about it

### A domain object related to another domain object
**Option 1**
1. Navigate to the home page
2. Click on "Test our Search API"
3. Click on "Search for all categories of events"
4. An API called to NASA's EONET will be made and you will see a list of categories.
5. Click on a category from the section "Categories"
6. You will see a description of the category
7. Enter a number in the search box representing for how many days in the past do you want to search for this event
8. Click on the search button
9. Click on any event
10. You will see detailed information of this event that is being fetched from NASA's EONET API
11. You will see a section called "Goals on our platform that aim to prevent such events". Under this section, you will see all goals on the platform that aim to reduce problems of the same category as this event is. Essentially, you will see a list of all goals on the platform that aim to prevent the type of event you are looking at.

**Option 2**
1. Log in as any user
2. Click on "Search Natural Events"
3. Repeat steps 3 through 11 of **Option 1** of this test

### An admin creates a user
1. Log in as admin
2. Click on "Manage Users"
3. Click on "Create new user"
4. Enter username and password (verifying password is required)
5. Click on Create user

### An admin lists all users
1. Log in as admin
2. Click on "Manage Users"
3. You will see a list of all available users
4. You will be able to search the list by username
5. The list will change it's content and length dynamically

### An admin edits/updates a particular user
1. Log in as admin
2. Click on "Manage Users"
3. You will see a list of all available users
4. Click on "Make Admin" to change the user's role to "admin" or "Make User" to change their role to "user"
5. Click on the user's username
6. You will be able to update the user's first name, last name and email.
7. When you have made the desired changes, click on the check mark in the upper right corner of the window

### An admin removes a user
1. Log in as admin
2. Click on "Manage Users"
3. You will see a list of all available users
4. Click on "Delete" for the user you would like to delete

## Technologies and libraries used besides from Mongo, Express, AngularJS, and NodeJS
    "bcrypt-nodejs": "0.0.3",

    "body-parser": "^1.15.1",

    "browser-sync": "^2.18.12",

    "cookie-parser": "^1.4.3",

    "ejs": "^2.5.6",

    "express": "^4.13.4",

    "express-session": "^1.15.3",

    "gulp": "^3.9.1",

    "gulp-clean-css": "^3.4.2",

    "gulp-header": "^1.8.8",

    "gulp-less": "^3.3.2",

    "gulp-rename": "^1.2.2",

    "gulp-uglify": "^3.0.0",

    "magnific-popup": "^1.1.0",

    "mongoose": "^4.4.15",

    "multer": "^1.3.0",

    "passport": "^0.3.2",

    "passport-facebook": "^2.1.1",

    "passport-local": "^1.0.0",

    "q": "^1.5.0",

    "scrollreveal": "^3.3.6",

    "textangular": "^1.5.16
