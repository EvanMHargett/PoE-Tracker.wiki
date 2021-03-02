# Login

---

As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

## Login Questions

- Will the user enter a username or an email address to login?

  - User will login via email and password.

- What routes should we use for login?

  - User will login via /login route

- Where should the user be redirected after login?

  - User will be redirected to the "/" route

- Will we allow OAuth authentication via a third party?

  - No

- What happens if the user doesn't exist yet?

  - Display the message "User authentication failed. Please try again."

- What happens if the user enters the wrong password?

  - Display the message "User authentication failed. Please try again."

- Should this story include allowing a user to reset their password?

  - Not yet -- maybe in a future story

- Should logging in use session-based or use token-based authentication?
  - We will use token-based authorization for now

## Login Acceptance Criteria

1. **Given** that I'm a logged-out user

   - **When** I'm on the /login route
   - **Then** there will be a login form with an email and password field and a "Login" button to submit the form.

2. **When** I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button

   - **Then** at the top of the form, I will see a message User authentication failed. Please try again.

3. **When** I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button

   - **Then** at the top of the form, I will see a message User authentication failed. Please try again.

4. **When** I try to fill out the form with a valid email and password and press Enter or press the "Login" button

   - **Then** I will be redirected to the homepage at the "/" route.

5. **Given** that I am a logged-in user

   - **When** I refresh the homepage at the "/" route
   - **Then** I will still be logged in

6. **Given** that I am an unathorized user
   - **When** I am at the "/login" route
   - **Then** I can click a button to register an account at the "/register" route

# Signup


As an unauthorized user, I want to be able to sign up for the website via a signup form, so that I can access PoE Tracker.

## Signup Questions

- Will the user enter a username and an email address to signup?

  - The user will need a username (alias) and an email address to signup

- Will we confirm their password during signup?

  - Yes. We will require the user to enter their password twice.

- What routes should we use for signup?

  - We will use "/signup" route

- Where should the user be redirected after signup?

  - The user should be redirected to "/" route

- Will we allow OAuth authentication via a third party?

  - Not yet -- maybe in a future story

- What happens if the user with the username or email already exists?

  - If the username exists, the user will be prompted with a message that says "That username already exists, please choose another"
  - If the email exists, the user will be prompted with a message that says "That email already exists, please choose another"
  - The correct form fields will not reset except for the ones that drew an error

- What happens if the user enters the wrong password confirmation?
  - The user will be prompted with a message that says "Passwords must match, learn to read before proceeding. This website is lost on you."

## Signup Acceptance Criteria

1. **Given** that I'm a user who has not signed up yet and

   - **When** I'm on the /signup route
   - **Then** there will be a signup form with an email, username, and password field and a "Sign Up" button to submit the form.

2. **When** I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button

   - **Then** at the top of the form, I will see a red message User with that email or username already exists.

3. **When** I try to fill out the form with a password shorter than 6 characters and press Enter or press the "Sign Up" button

   - **Then** at the top of the form, I will see a red message Password must be at least 6 characters long.

4. **When** I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button

   - **Then** I will be redirected to the homepage at the / route.

5. **Given** that I am a user that just signed up
   - **When** I refresh the homepage at the / route
   - **Then** I will still be logged in

# Demo User

---

As a first-time user who just wants to demo PoE Tracker, I want to be able to try out the site with a demo user login via a single button click on the login and signup form, so that I can access PoE Tracker without having to go through the trouble of creating a new account.

## Demo User Questions

- Will the user enter a username or an email address to login?

  - User will login via a button that automatically logs them in as the demo user


- Should logging in use session-based or use token-based authentication?
  - We will use token-based authorization for now

## Demo User Acceptance Criteria

1. **Given** that I'm a logged-out user

   - **When** I'm on the /login route
   - **Then** there will be a login form with an email and password field and a "Login" button to submit the form and a demo button.

2. **Given** that I am a logged-out user

   - **When** I click the demo button
   - **Then** I be logged in and redirected to the '/' page

# Logout

---

As a logged-in user, I want to logout via a button on the navigation bar, so that I can hide my account information to the rest of the users on this device.

## Logout Questions

- How will the user logout?

  - By clicking a logout button

- Where will the user redirect after logging out?

  - Redirect to the root '/' route as an unauthorized user

## Logout Acceptance Criteria

1. **Given** that I'm a logged-in user

   - **When** I hit the logout button
   - **Then** the server will activate the '/logout' path and redirect to home page as unauthorized user

2. **Given** that I'm a logged-in user

   - **When** I hit the logout button
   - **Then** the server will redirect to the root '/' route










# Flips


As a user, I want to be able to see all flips on the site. As a logged in user, I want to be able to create my own flips.
## Flips Questions

- What route will be used for displaying flips?

  - The "/" route will be used

- What information will a flip display?

  - The items required, output items, total price, total revenue, profit, and profit per trade.

- What routes should be used to create a flip?

  - We will use "/flips/new" route

- What is required for a user to make a post?

  - The user must be logged in
  - The user must provide at least 1 input item with a quantity used, and 1 output item with a quantity expected

- Will the main page of flips be filtered at all?

  - It will be sorted by profit, but unfiltered (all flips visisble)


## Flips Acceptance Criteria

1. **Given** that I'm a user who has not signed up yet and

   - **When** I'm on the / route
   - **Then** there will be a page displaying all the flips, with a note that says to login to be able to comment/favorite

2. **Given** that I'm a logged out user and 
   - **When** I'm on the /flips/new route
   - **Then** I will be redirect to the '/login' route and given an error message


3. **When** I try to fill out the form without a required input

   - **Then** at the top of the form, I will see a red message Please fill in all required fields

4. **When** I try to fill out the form with all fields 

   - **Then** I will be redirected to the homepage at the / route, and the flip will appear.


# Favorites


As a user, I want to be able to favorite flips such that I can view them more easily.
## Favorites Questions

- What route will be used for displaying favorited flips?

  - The "/users/:id/favorites" route will be used

- What information will a flip display?

  - The items required, output items, total price, total revenue, profit, and profit per trade.

- What routes should be used to create a flip?

  - Favorites will be created using a button beside each flip on the main page.

- What is required for a user to make a favorite?

  - The user must be logged in



## Favorites Acceptance Criteria

1. **Given** that I'm a user who has not signed up yet and

   - **When** I'm on the / route
   - **Then** there will a note that to favorite flips I need to login

2. **Given** that I'm a logged in user and 
   - **When** I'm on the / route
   - **Then** flips will have an icon that allows me to favorite it next to each flip

2. **Given** that I'm a logged in user and 
   - **When** I'm on the / route and have favorited a flip
   - **Then** the icon will be colored and the user can click it again to unfavorite it

3. **When** I'm on the /user/:id/favorites for my own user id

   - **Then** I will see all the flips that I have favorited

3. **When** I'm on the /user/:id/favorites for another users' user id

   - **Then** I will see a message stating you can only see your own favorites

# Favorites


As a user, I want to be able to favorite flips such that I can view them more easily.
## Favorites Questions

- What route will be used for displaying favorited flips?

  - The "/users/:id/favorites" route will be used

- What information will a flip display?

  - The items required, output items, total price, total revenue, profit, and profit per trade.

- What routes should be used to create a flip?

  - Favorites will be created using a button beside each flip on the main page.

- What is required for a user to make a favorite?

  - The user must be logged in



## Favorites Acceptance Criteria

1. **Given** that I'm a user who has not signed up yet and

   - **When** I'm on the / route
   - **Then** there will a note that to favorite flips I need to login

2. **Given** that I'm a logged in user and 
   - **When** I'm on the / route
   - **Then** flips will have an icon that allows me to favorite it next to each flip

2. **Given** that I'm a logged in user and 
   - **When** I'm on the / route and have favorited a flip
   - **Then** the icon will be colored and the user can click it again to unfavorite it

3. **When** I'm on the /user/:id/favorites for my own user id

   - **Then** I will see all the flips that I have favorited

3. **When** I'm on the /user/:id/favorites for another users' user id

   - **Then** I will see a message stating you can only see your own favorites




# Search


As a user, I can search for flips by multiple categories.
## Search Questions

- What route will be used for displaying searched flips?

  - The "/search/:query" route will be used

- What information will a flip display?

  - The items required, output items, total price, total revenue, profit, and profit per trade.

- What routes should a flip be searchable by?

  - Flips will be searchable by name of output/input, profit, profit/trade, and cost. 




## Search Acceptance Criteria

1. **Given** that I'm a user who has not signed up yet and

   - **When** I'm on the / route
   - **Then** there will be a search bar/ filter options that allow me to refine the flips I see

2. **Given** that I have inputted some search criteria
   - **Then** I will only see flips that match that criteria







# Comments


As a user, I can comment on flips to store information for later.
## Comments Questions

- What route will be used for displaying searched flips?

  - Comments should be displayed under all relevant flips on the main page, search page and favorites page.

- How can a user make comments?

  - An icon next to each flip can be clicked to open up a create comment field. 

- Can a logged out user create comments?

  - No.




## Comments Acceptance Criteria

1. **Given** that I'm a user who has not signed up yet and

   - **When** I'm on the / route
   - **Then** there will be a note saying that I must log in to create comments

2. **Given** that I am a logged in user and have clicked the create comment button
   - **Then** a text field will appear that lets me add a comment to a flip.

2. **Given** that I am a logged in user and have submitted a comment
   - **Then** the comment will appear underneath the relevant flip

