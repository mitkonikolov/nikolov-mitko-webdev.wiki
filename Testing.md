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
