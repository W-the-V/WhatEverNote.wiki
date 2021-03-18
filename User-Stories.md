# **User Stories**

## **Login**
As an **unauthorized user**, I want to **be able to login to the website via a form**, so that I can **access my private information**.

### **Questions**

- Will the user enter a username or an email address to login?
    - User will login via email and password
- What routes should we use for login?
    - User will login via `/login` route
- Where should the user be redirected after login?
    - User will be redirected to the `/home` homepage/ notebook dashboard
- Will we allow OAuth authentication via a third party?
    - Not yet -- maybe in a future story
- What happens if the user doesn't exist yet?
    - Display the message `Invalid Login please try again.`
- What happens if the user enters the wrong password?
    - Display the message `Invalid Login please try again.`
- Should this story include allowing a user to reset their password?
    - Not yet -- maybe in a future story

### **Acceptance Criteria**

1. **Given** that I'm a logged-out user and
    - **When** I'm on the `/` route
    - **Then** the user will be displayed a splash page.
2. **When** I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
    - **Then** at the top of the form, I will see a red message `Invalid Login please try again.`
3. **When** I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
    - **Then** at the top of the form, I will see a red message `Invalid Login please try again.`
4. **When** I try to fill out the form with a valid email and password and press press Enter or press the "Login" button
    - **Then** I will be redirected to the homepage at the `/home` route.
5. **Given** that I am a logged-in user
    - **When** I refresh the homepage at the `/home` route
    - **Then** I will still be logged in
6. **Given** that I am a logged-out user
    - **When** I try to navigate to the homepage at the `/home` route
    - **Then** I will be redirected to the `/` route

## **Signup**

As an **unauthorized user**, I want to **be able to sign up for the website via a signup form**, so that I can **access WhatEverNote**.

### **Questions**

- Will the user enter a username and an email address to signup?
- Will we confirm their password during signup?
- What routes should we use for signup?
- Where should the user be redirected after signup?
- Will we allow OAuth authentication via a third party?
- What happens if the user with the username or email already exists?
- What happens if the user enters the wrong password confirmation?

### **Acceptance Criteria**

1. **Given** that I'm a user who has not signed up yet and
    - **When** I'm on the `/signup` route
    - **Then** there will be a signup form with an email, username, bio, and password field and a "Sign Up" button to submit the form.
2. **When** I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
    - **Then** at the top of the form, I will see a red message `User with that email or username already exists.`
3. **When** I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Sign Up" button
    - **Then** at the top of the form, I will see a red message `Password must be at least 6 characters long.`
4. **When** I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
    - **Then** I will be redirected to the homepage at the `/home` route.
5. **Given** that I am a user that just signed up
    - **When** I refresh the homepage at the `/home` route
    - **Then** I will still be logged in

## **Demo User**

As a **first-time user who just wants to demo WhatEverNote**, I want to **be able to try out the site with a demo user login via a single button click on the login and signup form**, so that I can **access WhatEverNote without having to go through the trouble of creating a new account**.

### **Questions**

- What will happen when I click on the demo user button?
- What will the demo user see when they log in?

### **Acceptance Criteria**

1. **Given** that I'm not logged in
    - **When** I click the Demo link
    - **Then** I will be rerouted to the /home path

## **Logout**

As a **logged-in user**, I want to **logout via a button on the navigation bar**, so that I can **hide my account information to the rest of the users on this device**.

### **Questions**

- How will a user be able to log out?
- Where should the user be redirected after successfully logging out?
- What will happen to the user's session when he/she successfully logs out?
- What if the user hits the backspace button after successfully logging out?

### **Acceptance Criteria**

1. **Given** that I'm a logged in user
    - **When** When I'm on the /home
    - **Then** Then there will be a navigation bar at the top that will include a log out button for the user to click
2. **Given** Given that I'm a user that has recently logged out
    - **When** I try to click the back button to go to the previous page (/home or /profile route)
    - **Then** Then I will be redirected to the / route, as my session expired when I logged out

## Notes

As a logged-in user I would like to **create and edit my notes** so I can **store my notes** in a notebook.

## Questions

- How do I create a note?
- How do I save a note?
- How can I edit a note?
- How can I delete a note?

### Acceptance Criteria

1. **Given** that the user already has a notebook
    - **When** I'm on the dashboard
    - **Then** there will be a '+' button on left navigation linking to a new blank note.
2. **Given** the note has content
    - **When** the note is open/active
    - **Then** the save button will be displayed on the note editor for now
3. **Given** the note already exists
    - **When** I open the note
    - **Then** it will update when I begin typing into it.
4. **Given** I am logged in
    - **When** when I open the menu or note
    - **Then** I can click a delete button to remove the note from my account.
## **Notebooks**

As a logged in user I would like to create notebooks which will contain notes.

### ***Questions***

- How do I create a notebook?
- How do I add notes?
- How can I edit a notebook?
- How can I delete a notebook?
- How can I search my notebooks?

### **Acceptance Criteria**

1. **Given** the user is logged in
    - **Then** there will be a default notebook created when the account was made.
    - **Then** I can create a new notebook using a "Create new notebook" button on the Notebooks Display Page.
2. **Given** that I am inside a notebook, 
    - **Then** my notes will be listed to the side and the rich-text editor will be displayed to make a new note. I can also use the actions button in the table for that specific notebook  and select "Add a note"
3. **Given** that I have selected a notebook or am inside a notebook
    - **Then** I can edit the notebook by selecting among its actions. Actions include: delete notebook, rename notebook, share 
   notebook, add new note, add to shortcuts
4. **Given** that there is at least one note in the folder
    - **Then** I can delete a note using the note's actions which will be located at the end of its row in the display table. The note will be moved to trash. 
5. **Given** that there is at least one notebook I can search for notebooks using the search feature at the top of the page on where the notebook table is displayed. 

## **Tags**

As a logged-in user I would like to **add tags to my notes** so I can **organize and find my notes** by tags.

### **Questions**

- How do I add a Tag?
- How do I find notes by Tags?
- How do I remove a Tag?
- How do I edit a Tag?

### **Acceptance Criteria**

1. **Given** that the note is not yet created
    - **When** I create a note
    - **Then** there will be a place to add the tags that I want to the note
2. **Given** that the note is already created
    - **When** I am viewing a note
    - **Then** I will see an edit button by the listed tags
    - **When** I am viewing a note
    - **Then** I will see an x button by the tag, that when clicked will delete the tag from the note
3. **Given** that the note is already created and I am trying to search by tag
    - **When** on the left navigation panel, I will be able to click a "Tag" button that lists all of my created tags
    - **Then** I can click any of the created tags that will show a search with all of my notes that have that tag.

## Rich Text Formatting

As a logged-in user I would like to ** Use a rich text editor ** to format and edit my notes.

## Questions

- Can I change the justification of a note?
- Can I change the font, color, size and boldness of the text in my note?
- Can I use bullet points or numbered lists in my notes?
- Can I add links to my notes?
- Am I able to add photos or videos to my notes?

### Acceptance Criteria

1. **Given** that a user is logged in
    - **When** I am on 'notepad' (the text editor) 
    - **Then** I have the ability to change my text formatting ie. Justify-left, center , Justify-right. 
2. **Given** that a user is on the notepad
    - **When** I highlight a portion of the text and change the font, color and style of the text
    - **Then** only that portion of the text is edited. 
3. **Given** that a user is on the notepad
    - **When** a user clicks on the Rich Text formatting button for color, highlighting, font etc
    - **Then** the text typed after the button-click will match the requested formatting/style.
4. **Given** that the user has their desired text highlighted
    - **When** a user clicks on the embedded link tag
    - **Then** the user enters in the url for the links location and it saves the embedded link as a link in the note
5. **Given** that the user is on the notepad
    - **When** a user clicks on the add video/photo button
    - **Then** the user is asked to imput a url to the video/ asked to upload a file from their machine. 
6. **Given** that the user is on the notepad
    - **When** a user clicks on the bulleted list or numbered list
    - **Then** The note is formatted in a bulleted list or numbered list.