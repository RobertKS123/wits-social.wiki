## Software Architecture
- WITS Social will operate within the 2-tiered prototypical client-server model.
- The project will be made available via a web-based application and will thus operate within an execution-based environment (browser). 
- The intention is to code in a responsive mobile-first manner.
- The frontend (View) will be driven by html, bootstrap, JavaScript, and the React JS framework.
- The backend will be driven by php and the database to be used is a MySQL database.
- The selected server is hosted by 000WebHost/Hostinger.
- Communication between the server and the clients will be via the https protocol.
- Since the application is web-based, it will run on multiple operating systems including Windows, Linux, Mac, iOS, and Android.
- The primary development platform that will be used is VS Code.


## Software Design
- Sprint 1 functional requirements received include registration, login, and a forgot password facility.
- The client has requested that the above three use cases are implemented throughout the course of Sprint 1.
- The forgot password facility has been added to the backlog as it is a complicated server-side task that will be implemented throughout the course of multiple sprints.
- The primary requirement received for Sprint 2 is a scrolling home page component that allows end users to browse through a list of podcasts.
- The primary focus for Sprint 3 is to be able to add a comment, to like a specific podcast and for a user to be able to upload a podcast.
- This component has multiple sub tasks that have been implemented.
- Elaboration on these in the high-level design segment of this page.

## High-Level Design (HLD)
The following segment gives an overview of the entire system to date (as of sprint 2 concluding on 08/05/2022): 
- Component **LANDING PAGE**: This module encompasses the components **LOGIN **and **REGISTER **and will be the first interface that an end-user will see.
- Component **HOME**: The structure of the home page is similar to that of TikTok. However, it differs in that users scroll through a list of podcasts and not a list of videos. Each **PODCAST** instance that is rendered is a react component and encompasses sub-components **AUDIO** and **COMMENT**.
- The AUDIO and COMMENT components are specific to the podcast they reside in.
- **AUDIO** is responsible for making the audio of the podcast available to the end user.
- **COMMENT** is responsible for displaying all comments for a particular podcast. (Contrasted to TikTok where there exists a comments section for each video).
- A user is able to add a comment to a specific podcast as well as like a specific podcast.

## Landing Page
* When the user first enters the website url, they will be open the LANDING PAGE. They will be presented with 2 options - either click the SIGNUP button or LOGIN BUTTON.
* The signup button will take the user to the signup page
* The login button will take the user to the login page 

## Signup Page
* On this page, the user will be able to fill in their information in order to register themselves as  user for our app and therefore will be able to use our app
* The information that they need to provide is:
1. A username
2. An email address
3. A password (it must be between 8-24 characters. It must include an uppercase letter, a number and a special character).
4. A confirm password that matches the previous password
* Once the user has filled in all this information, when clicking the SIGN UP button, it posts all of this information to the database
* After clicking the button, the user will be taken to the home page
* If the user by mistake clicked the signup button on the landing page but is already a registered user, there is a LOGIN button. If the user presses this button, they will be taken into the login page 

## Login Page
* On this page, an already registered user will be able to login to the app and therefore be able to use it.
* The information that the user will need to provide us is:
1. Their email address 
2. Their password
* If the username and password match, and they click the LOGIN button, then the user will be taken to the home page
* If the user by mistake clicked the ;login button on the landing page but is not a registered user, there is a SIGNUP button. If the user presses this button, they will be taken into the signup page 

## Home Page
* This page displays all the podcasts on the database in a scrollable view.
* Each podcast has:
1. A title
2. A description
3. A user who uploaded the podcast
4. A play button which allows the user to play, pause, fast-forward and rewind the podcast audio
5. A comment box which displays all of the comments that are linked to each podcast
6. A profile picture of the suer who uploaded the podcast
7. A background image
8. A like button
* The user is able to scroll through all the podcasts and listen to each podcast and view all the comments associated with each podcast

### Comment Box on Home Page
* The user is able to scroll through all the comments associated with each podcast
* The user is able to add a comment to each podcast

## Upload Page
* A user is able to upload a podcast to the database so that it can be featured on the home page
* A user must include the following when uploading a podcast:
1. A title
2. A description
3. Either a mp3 file or wav file

# SPRINT 4

## Trending Page
* This page displays all the podcasts on the database in a scrollable view with the podcasts with the most likes being displayed first.
* Each podcast has:
1. A title
2. A description
3. A user who uploaded the podcast
4. A play button which allows the user to play, pause, fast-forward and rewind the podcast audio
5. A comment box which displays all of the comments that are linked to each podcast as well as an insert box where a user can add a comment to a specific podcast
6. A profile picture of the suer who uploaded the podcast
7. A background image
8. A like button
* The user is able to scroll through all the podcasts and listen to each podcast and view all the comments associated with each podcast

## Account Page
* A LOGOUT button where a user is able to logout of the app

## Inbox Page
1. A search bar at the top where users are able to search for users to directly message them
2. A view which displays all the usernames of the users which the current user is direct messaging
3. In each conversation, it displays the previous conversation between the user and another user
4. You are able to also post a new message in the conversation with the input box
5. The conversation also displays the other user's username at the top of the page and profile picture between each line of the conversation 


## Database Structure
- The following Entity Relationship Diagram gives a broad overview (as of Sprint 3) of how data will be structured within the MySQL Database:

![Sprint3_ERD](https://user-images.githubusercontent.com/85442911/169067977-6cdfe1ff-fcbd-4a6a-a377-f49b97f941bc.PNG)

- The following ERD illustrates the finalized table structure (with the additions required for direct messaging) for Sprint 4:

![Capture](https://user-images.githubusercontent.com/85442911/171935360-a125170a-679d-4a4f-bda1-a3b583909f3f.PNG)


