# New account creation

### Create
* As a potential user, I can complete the sign up form so that I can have an account with Goodbois
#### Acceptance Criteria
- [ ] If valid data has been entered in the form, the account is created and a session is created
- [ ] The new user is redirected to their account page
- [ ] If invalid data has been entered, the form re-renders with the entered data and displays the appropriate error messages
### Read
* As a potential user, I can navigate to the sign up page so that I can see the account creation form
#### Acceptance Criteria
- [ ] The home page should have a sign up button that redirects the user to the sign up form page
- [ ] The sign up page should have a title of 'Create Account'
- [ ] The sign up page should render the sign up form
- [ ] The new account sign up form should have inputs for name, email, password, confirm password, and a create account button
- [ ] The sign up page should have a link to the sign in page if the potential user already has an account

# Account login

### Create
* As a user, I want to log in to my account so I can have full access to the Goodbois website
#### Acceptance Criteria
- [ ] If valid data has been entered in the form, the user is logged in and a session is created
- [ ] The user is redirected to their account page
- [ ] If invalid data has been entered, the form re-renders with the entered data and displays the appropriate error messages
### Read
* As a user, I want to navigate to the log in page so that I can log in to my account
#### Acceptance Criteria
- [ ] The home page should have a log in button that redirects the user to the login form page
- [ ] The log in page should have a title of 'Log in'
- [ ] The log in page should render the log in form
- [ ] The log in form should have inputs for email, password, and a Log in button
- [ ] The log in page should have a link to the sign up page if the user does not have an account

# Demo login
* As a potential user, I want to demo the site so I can see if I would like an account with Goodbois
### Create
#### Acceptance Criteria
- [ ] When the potential user clicks on the Demo User button, they are logged in with default credentials and a session is created
### Read
#### Acceptance Criteria
- [ ] The home page should have a Demo User button

# Create a new dog park

### Create
* As a logged in user I can add a dog park to the database so that I can contribute to the site and share dog parks in my area
#### Acceptance Criteria
- [ ] There should be a button that will take me to a form for creating a new dog park entry
- [ ] The form should clearly indicate what information is necessary
- [ ] If the form is submitted with invalid data, the form should re-render with error messages
- [ ] If the form is submitted correctly I should be redirected to the dog parks page
### Update
* As a logged in user I can edit a dog park I have added to the database so that current information about the park is up to date
#### Acceptance Criteria
- [ ] There should be a button that will take me to a form for editing a dog park entry
- [ ] The form should have the same fields available as creating a new dog park entry
- [ ] The form should have an additional field to mark the dog park as closed
- [ ] There should be a button on the form to cancel without making changes that will redirect to the dog parks page
- [ ] If the form is submitted with invalid data, the form should re-render with error messages
- [ ] If the form is submitted correctly I should be redirected to the dog parks page

# Add a dog park to user's dog park list

### Create
* As a logged in user I can save a dog park to my list so that I have easy access to dog parks I may want to visit 
#### Acceptance Criteria
- [ ] There should be a button associated with each dog park that will add that dog parks information to my list without refreshing the page
- [ ] If a user that is not logged in the button to save a park should not appear 
- [ ] If I have already saved a park to my list the button should show as name 'Saved' and not allow me to add again
### Read
* As a logged in user I can navigate to my dog park list so that I can view my saved dog parks and choose which one I want to visit
#### Acceptance Criteria
- [ ] There should be a button on the nav bar once I log in that will take me to the page containing my dog park list
- [ ] The list of parks should be easy to read and tell apart from one another
- [ ] Each park should contain a link to that parks' single resource page
### Update
* As a logged in user I can mark parks on my list as 'Visited' so that when seeing my dog park list I am able to easily see which parks I've visited
#### Acceptance Criteria
- [ ] There should be a drop down that I can click on to change the status of a park
- [ ] The default value for the drop down should be 'Want to Visit'
- [ ] I should be able to change the status of the park to 'Visited'
### Delete
* As a logged in user I can delete parks from my dog park list so that they do not populate on my list if I no longer want them saved
#### Acceptance Criteria
- [ ] There should be a delete button clearly associated with each park on my list
- [ ] If I click on the delete button I should receive a message asking if I am sure I want to delete this park
- [ ] If I confirm deletion my park should be removed from my list without refreshing the page
 
# Post a dog park review

### Create
* As a logged in user I can leave a review of a dog park on the site so that others have my thoughts of the park available to them
#### Acceptance Criteria
- [ ] There should be a 'Leave a Review' button available to me only as a logged in user
### Read
* As a user I can read reviews left by logged in users of parks to gather more information about parks I might want to visit
#### Acceptance Criteria
- [ ] When I click on a park to go to its page its associated reviews will load along with it
### Update
* As a logged in user I can edit my review of a park so that it can more accurately relay my current thoughts on a park
#### Acceptance Criteria
- [ ] There should be an edit button associated with only reviews I have written
- [ ] If I click on the edit button I should be taken to a form in which to edit my review
- [ ] When I save my edit the new review the parks page will show my new review of the park upon refresh
### Delete
* As a logged in user I can delete my review of a park so that it is no longer available to anyone if I have changed my mind
#### Acceptance Criteria
- [ ] There should be a delete button associated with only reviews I have written
- [ ] If I click on the delete button I should receive a message asking if I am sure I want to delete my review
- [ ] If I confirm deletion my review should be removed from the parks page without redirect of the page

# Search for a dog park

### Read
* As a user I can enter in a name of a dog park to be taken to that dog parks page so I can see it's related information
#### Acceptance Criteria
- [ ] There should be a search bar available to me on the main page with an associated submit button
- [ ] When the submit button is pressed if the park name in the search bar is valid it should take me to that parks page
- [ ] If the park name is not valid I should get an error message that alerts me the park is not found