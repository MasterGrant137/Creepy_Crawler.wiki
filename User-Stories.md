# User Stories
***Search Bar***
As a user I want a search feature so I can find relevant information on the web.
**Acceptance Criteria**
- [ ] queries should show up in history
- [ ] search bar can be accessed but history is not recorded when not signed in
- [ ] validator for no empty searches
- [ ] pagination for search results
- [ ] traverse seed URLS
- [ ] links have relevant data
- [ ] selecting a link should show up in history
---
***Create and Read History Entry***
As a user I want my search queries to update my history so I can view them later.
**Acceptance Criteria**
- [ ] create when query is submitted or link is hit
- [ ] display entries for user by infinite scroll along with timestamps
---
***Update History Entry***
As a user I want the entry I select (either a search or a visit) to move to the top of my history and redirect me so that I can re-search, maintaining a useful log of my activity.
**Acceptance Criteria**
- [ ] edit that entry’s timestamp when clicked
- [ ] organize history by timestamps
---
***Delete Entry From History***
As a user I want a delete option available so I can remove entries from my history.
**Acceptance Criteria**
- [ ] button associated with each entry, sending delete request
- [ ] delete all entries button with "Are you sure?" prompt
---
***Create Theme***
As a user I want a create theme feature so I can customize my aesthetics of the site to my liking.
**Acceptance Criteria**
- [ ] post a new theme to database associated with user
- [ ] validate so user doesn't go past a certain number of saved themes
- [ ] color wheel implementation
- [ ] store the values for React inline styling
- [ ] If the user doesn't change any theme, assure that the form is not able to be submitted just so POST requests aren't spammed
---
***Read Theme***
As a user I want to be able to select any of my past saved themes so I can switch themes of my site, instantly.
**Acceptance Criteria**
- [ ] pull the values stored in database and applied them in state to all pertinent React inline style attributes
- [ ] theme section in settings for all CRUD operations
- [ ] update event should allow user to preview the effect of changes (in state) but not commit to db until submit is pressed
- [ ] Protect the user from themselves by assuring the pathway to changing the theme is always visible, regardless of what theme they pick.
---
***Update Theme***
As a user I want an edit theme feature so that the themes I've created continue to appeal to me.
**Acceptance Criteria**
- [ ] patch the particular theme selected, associated with the user, stylistically the same as post but with different request
- [ ] If the user doesn't change any theme, assure that the form is not able to be submitted just so PATCH requests aren't spammed
---
***Delete Theme***
As a user I want a delete them feature so I can purge themes I no longer want or make room for themes I wish to create.
**Acceptance Criteria**
- [ ] deletes associated theme from db
- [ ] if all themes are deleted, the default theme is implemented
---
***Replace Default README File***
As a Project Manager, I want to see a completed Readme file so that I can understand more about your project. 
**Acceptance Criteria**
- [ ] Readme located at the root of your project has been updated with info from the wiki.
- [ ] Make the README a React component for in-application rendering.
---
***Replace Default Favicon File***
As a Project Manager, I want to see an updated favicon so that I can easily identify your application in a list of tabs. 
**Acceptance Criteria**
- [ ] display a spider favicon
---
***Deploy for the First time***
As a Developer, I want to deploy my starter app to Heroku so that I can make sure I can deploy changes consistently. 
**Acceptance Criteria**
- [ ] The cloned starter app has been deployed to Heroku.
---
***Create About Links on the Home Page***
As a Developer, I want to display links to my GitHub and LinkedIn profiles so that prospective hiring managers can learn more about me after looking at my project. 
**Acceptance Criteria**
- [ ] Links to your LinkedIn and GitHub profiles should appear on the homepage of your application 
- [ ] The About page renders the README component.
---
***Signup Functionality***
As a User, I want to create an account so I can use the website. 
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Sign Up (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a sign up form.
- [ ] After filling out the form and clicking a Submit button an account is created. 
- [ ] A message is displayed to the user indicating that the account has been created. (optional)
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user has some indication that the user is now logged in. 
---
***Login Functionality***
As a User, I want to login with my previously created account so I can use the website. 
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log In (only when not already logged in)
- [ ] When clicking the link/button the user is redirected to a login form. 
- [ ] After filling out the form with username and password and clicking a Login button the user is logged in.  
- [ ] A message is displayed to the user indicating that the user has successfully logged in (optional) 
- [ ] The user is redirected to an appropriate page (determined by the developer)
- [ ] The user can visually identify they’ve been logged in by having their username displayed in the navigation bar. 
---
***Error Handling Complete***
As a Developer, I want to validate the LogIn/Signup forms being submitted so my users have a good experience when using my application. 
**Acceptance Criteria**
- [ ] (Log In) If the username/password combination is wrong, or the user does not exist the login fails. 
- [ ] (Log In) A message is displayed to the end user indicating which fields are invalid. 
- [ ] (Sign Up) If the username/email already exists, the signup form fails
- [ ] (Sign Up) A message is displayed to the end user indicating which fields are invalid. 
---
***Logout Functionality Complete***
As a Logged In User, I can log out of my account so I can ensure it isn’t used without my permission. 
**Acceptance Criteria**
- [ ] A link/button appears in the navigation for Log Out (only when logged in)
- [ ] When clicking this button/link the session ends and the user is logged out. 
- [ ] When refreshing the page or traveling to other pages the user does not appear to be logged in 
- [ ] The logged out user can log in with a separate account without issue. 
---
***Demo Login Functionality Complete***
As a Project Manager, I can use a Demo Account so that I can use the application without having to use the signup form.  
**Acceptance Criteria**
- [ ] A link/button appears in the navigation form and/or Login Form titled “Demo Login”  (only when logged out)
- [ ] When clicking this button/link the user is automatically logged in as a Demo User (a previously created account for testing) without the need to fill out the signup/login form. 
- [ ] The user is redirected as if they successfully completed the Log In form.
---
***Auth Styling Complete***
As a User, I would like to see at least basic styling on the signup and login forms so that the application doesn’t appear too similarly to the default application provided. 
**Acceptance Criteria**
- [ ] circular profile default image
- [ ] drop down for user menu
- [ ] if not signed in then the drop down just says sign in
---
***Bonus Features***
As a user I would eventually like to have these features to enrich my experience.
- [ ] **(Functionality)** option to auto purge history from after a specified time (perhaps a couple clicked auto parameters: 30 secs, a week, a month), perhaps there’s a hard minimum like a month or so
- [ ] **(Functionality)** Search your search history, specify video and such
- [ ] **(Style/Functionality)** profile pic CRUD, can be any file type AWS but cap on videos, the text for the change media button changes dependent on what media is there, change photo, change gif, change video, etc., this will have to be added to the settings route, default is change photo, implement local to do this when settings rose is reached and proper is hit
- [ ] **(Display)** individual web pages (when link is clicked, as opposed to redirecting through Google)
- [ ] **(Display)** Set default themes, perhaps one of them could be a Halloween theme with an image of some kind
- [ ] **(Style)** implement modal when hovering loaded pages
- [ ] **(Style)** logo on search page should have a spider hanging from it, perhaps it can be replaced in the theme settings
- [ ] **(Style)** organize history by days and individual entries by hours
- [ ] **(Functionality)** links can be added to default folder, bookmarks need to be in the drop down menu, under history and above theme
- [ ] **(Functionality)** bookmarks can be placed in folders
- [ ] **(Style)** incognito mode, triggers theme change;
- [ ] **(Style)** pressing logo triggers animation, perhaps a spin
- [ ] **(Style/Functionality)** “I’m feeling lucky” spin animation/random link in genre functionality Display - [ ] fetch from an API to display the holiday it is today, no matter how minuscule => these could be linked
- [ ] **(Functionality)** scrape sites you want at the click of a button and be able to specify what type of data you want back
