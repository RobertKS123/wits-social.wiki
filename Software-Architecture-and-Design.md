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
- This component has multiple sub tasks that have been implemented.
- Elaboration on these in the high-level design segment of this page.

## High-Level Design (HLD)
The following segment gives an overview of the entire system to date (as of sprint 2 concluding on 08/05/2022): 
- Component **LANDING PAGE**: This module encompasses the components **LOGIN **and **REGISTER **and will be the first interface that an end-user will see.
- Component **HOME**: The structure of the home page is similar to that of TikTok. However, it differs in that users scroll through a list of podcasts and not a list of videos. Each **PODCAST** instance that is rendered is a react component and encompasses sub-components **AUDIO** and **COMMENT**.
- The AUDIO and COMMENT components are specific to the podcast they reside in.
- **AUDIO** is responsible for making the audio of the podcast available to the end user.
- **COMMENT** is responsible for displaying all comments for a particular podcast. (Contrasted to TikTok where there exists a comments section for each video).



## Database Structure
- The following Entity Relationship Diagram gives a broad overview of how data will be structured within the MySQL Database:

![sprint_2 drawio](https://user-images.githubusercontent.com/85442911/166263796-10a0bd07-1a48-4d17-8767-2984397de8ab.png)

