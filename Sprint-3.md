# Sprint 3

## Sprint Planning Meeting

Date: 12 May 2022

Platform: Microsoft Teams

Requirements from the client:
* A user must be able to upload a podcast
* A user must be able to like a podcast 
* A user must be able to add a comment to a specific podcast 

## Daily Scrum Meetings

### Friday 13 May:

Alan Burke:
* Researched unit testing with jest in react. Link: https://www.youtube.com/watch?v=3e1GHCA3GP0

Alexandros Papademetriou:
* Checked what diagrams we needed to complete for sprint 3

Chad Rayd:
* Looked into how to integrate circle ci with our project

Hlamolo Mhlanga:
* Researched how to write unit tests for react projects

Malcolm:
*

Nyengerai Blessed:
* Looked into how to send an email using PHP.

Robert Schwarz:
Started coding the Create/Upload page for podcasts 

Sean Terespolsky:
* Began creating preliminary Figma for the Upload and Comment Pages.

Socrati Balassis:
* Began writing user stories for Sprint 3

### Monday 16 May:

Alan Burke:
* Looked at the creation/insertion of comments with date and time of submission. Link: https://www.delftstack.com/howto/php/how-to-convert-datetime-to-string-in-php/

Alexandros Papademetriou:
* Researched how the like component would work 

Chad Rayd:
* Started coding the like component 

Hlamolo Mhlanga:
*  Researched about integration tests, jest and circleCI

Malcolm:
*

Nyengerai Blessed:
* Looked into different ways to Authenticate an email using php.

Robert Schwarz:
Created the upload component and axios for uploading podcasts 

Sean Terespolsky:
* Continued with Figma for this sprint.

Socrati Balassis:
* Looked into UML diagrams and what would be needed for the sprint

### Tuesday 17 May:

Alan Burke:
* Created PHP script to upload an audio file/podcast.

Alexandros Papademetriou:
* Carried on trying to work on the like button

Chad Rayd:
* Carried on coding the like component

Hlamolo Mhlanga:
*  coded a unit test for a simple javascript code 

Malcolm:
*

Nyengerai Blessed:
* Decided on using a 5 digit code that will be sent to a user email in order to verify it.

Robert Schwarz:
Did the CSS for the upload page, helped with the Like component for the home page 

Sean Terespolsky:
* Began researching into implementing a Live Chat Feature, finished with Figma for Upload and Comment Pages.

Socrati Balassis:
* Began Activity Diagrams for Sprint 3


### Wednesday 18 May:

Alan Burke:
* Looked into using composite primary key (podcast_id and user_id) to uniquely identify like instances.

Alexandros Papademetriou:
* Went over the different diagrams and what we needed to do

Chad Rayd:
* Finished coding the like component 

Hlamolo Mhlanga:
*  used my code from yesterday to run tests from CircleCI

Malcolm:
*

Nyengerai Blessed:
* Started working on the front end of the email authentication.

Robert Schwarz:
Started the validation for the the Create page

Sean Terespolsky:
* Continued with research into Live Chat, also looked at Github Wiki to see what we need for this sprint - in terms of documentation.

Socrati Balassis:
* Finished Activity Diagrams for Sprint 3


### Thursday 19 May:

Alan Burke:
* Today I revised the ERD on the wiki and added a table to keep track of which users have liked which podcasts. 
* Created PHP script to insert comments for podcasts.
* Created PHP script to like or unlike a particular podcast.

Alexandros Papademetriou:
* Researched and worked on the comment button

Chad Rayd:
* Started coding the comment component

Hlamolo Mhlanga:
*  Looked into a react testing crash course and also continued with writing simple unit tests.

Malcolm:
*

Nyengerai Blessed:
* Continued working on the front end of the email authentication.

Robert Schwarz:
Completed the Validation for the podcast upload

Sean Terespolsky:
* Found great back-end resources to assist Alan with PHP implementation for live chat, also finished the UML diagrams I was working on.

Socrati Balassis:
* Had other course commitments so only revised diagrams


### Friday 20 May:

Alan Burke:
* Created class diagram with the use of the following links:
* https://app.diagrams.net/
* https://www.c-sharpcorner.com/UploadFile/ff2f08/association-aggregation-and-composition/
* https://www.visual-paradigm.com/guide/uml-unified-modeling-language/uml-aggregation-vs-composition/
* Created BUILD files with npm run build.
* Uploaded BUILD files to server.

Alexandros Papademetriou:
* Worked on the documentation needed for sprint 3

Chad Rayd:
* Finished coding the comment component

Hlamolo Mhlanga:
*  Wrote unit tests for Sign up and sign in components.

Malcolm:
*

Nyengerai Blessed:
* found some resources with information on how to send an email from the server using php.

Robert Schwarz:
Completed the program merge and fixed some CSS that was bugged after the merge

Sean Terespolsky:
* Realised that live chat is more of a Sprint 4 requirement and hence, carried on recording the documentation for Sprint 3 on Github repo.

Socrati Balassis:
* Wrote tests for other courses and began and finished Sequence diagrams for this sprint



## Sprint Review Meeting

Date: 22 May 2022

Platform: Microsoft Teams

Comments from client:
* The client was happy with the progress made for this sprint
* All aspects of the clients requirements were met 
* The client suggested a few changes to be made:
1. Change the color of the like button
2. Remove the border around the comments
3. Edit the upload page to look better
4. Make sure that there is a difference between a button and a text-insert tab

## Sprint Retrospective Meeting
* This sprint went well.
* The time-frame for this sprint was shorter than usual so less was needed to be accomplished.
* Tasks could have been split up more evenly.
* Ran into CSS styling issues due to time constraints. Most time was spent debugging the logic of the Upload component. (Front-end and Back-end)
* Struggled to complete email verification and email authentication on both the front-end and back-end.
* Time constraint made it difficult but we managed to get good work done
* Other course commitments and the short time frame of the sprint made it difficult to work continuously on the project

## Backlog Refinement

* Email verification
* Forgot password option