# Date: 06.12.2018

## Objectives (Executive Summary)

The aim of the milestone is to make sure that a registered user can create a post and list the main stream of memories. A registered user should be able to like and/or comment a post. Also, a registered user should be able to view his/her profile and edit those information.

## Deliverable and Their Status
| Task | Status |
|---|---|
| Add title, story and a tag to a memory | Done |
| Add multimedia objects to a memory | Done |
| Create and send the memory | Done |
| View the main stream of memories (Memory Feed) | Done |
| Like a memory | Done |
| Comment a memory | WIP |
| View profile | Done |
| Edit profile information | WIP |
| Edit profile picture | WIP |

_- WIP indicates the feature is still in **work in progress** stage._

## Evaluation of Status of Deliverables
Overall, we were not quite successful reaching in this milestone. Unfortunately, some of the tasks are partially completed and over due since we have not been able to predict the obstacles in front of us whilst developing.

* **Add title, story and a tag to a memory:** Currently, a registered user can add a title, story and several tags to a memory which he/she intends to post. This is a success.  
* **Add multimedia objects to a memory:** A registered user can add several multimedia objects to a memory. Those objects are in format of images, videos and audio files.  
* **Create and send the memory:** A registered user can send the memory which is created on above stages. A problem exists when a slow internet connection exists resulting a failure in the communication between the server and the application. This will be fixed in a short due.  
* **View the main stream of memories (Memory Feed):** A registered user can view the main memory stream (also called the Feed). The list of memories shown will belong to the followed users.  
* **Like a memory:** A registered user can like any post he/she can see.  
* **Comment a memory:** A registered user will be able to comment on any post he/she can see in the future. This feature is implemented in back-end but yet to be implemented on Android and Front-end.  
* **View profile:** A registered user can view the profile of his/her own.  
* **Edit profile information:** A registered user will be able to edit his/her profile in the future. This feature has not been completed yet.  
* **Edit profile picture:** A registered user will also be able to change his/her profile picture in the future. This feature has not been completed yet.  

## Coding work done by each team member
| Team member | Work done |
|---|---|
| Dilara Gökay | <ul><li>Resolved an authentication issue occuring during login.</li><li>Added team logo as favicon.</li><li>Integrated create post functionality with Material UI and connected to backend.</li><li>Added navigation bar.</li><li>Prepared scenario for customer demo.</li></ul> |
| Abdülkadir Aslan | <ul><li>Working on Edit profile functionalities.</li></ul> |
| Yusuf Başpınar |<ul><li>Worked on the structure of the backend. </li><li> Edited like function accordingly.</li><li>Edited comment function and searched for annotation related issues to be used in comment section.</li></ul> |
| Alaattin Kaan Cerrah | <ul><li>Working on Edit profile information. </li><li> Working on Edit profile picture. </li></ul> |
| Büşra Hilal Cirit | <ul><li>Created profile page and implemented API connection for show profile page function.</li><li>Integrated Material UI Kit to old version of Frontend therefore changed login and register pages.</li><li>Connected login and register page to the backend.</li></ul>|
| Yunus Emre Demirci |<ul><li>Working on comment a memory </li></ul>|
| Berke Esmer | <ul><li>Implemented the API connection functions for creating a memory.</li><li>Implemented the API connection functions for viewing memory feed. </li><li>Implemented the API connection functions for viewing profile page.</li><li>Creating dummy data to test functionalities</li></ul>|
| Emre Koç | <ul><li>Upload post media and relate these media with the create post. </li><li>Adding get user profile and edit . </li><li>List basic homepage information for registered user . </li><li>Working on profile page and upload profile photo. </li></ul> |
| Yunus Ege Saygılı | <ul><li>Edited the user table.</li><li>Implemented the follow feature.</li><li>Implemented profile photos for registered users.</li><li>Implemented the Homepage feature.</li><li>Working on search and recommendations.</li></ul>|

## Related requirements
## 1.5. Post (Memory)
* **1.5.1.** Comment & Like
   * **1.5.1.1.** Comment
      * **1.5.1.1.1.** User should be able to comment on memories.
      * **1.5.1.1.2.** User should be able to add subcomments on comments.
      * **1.5.1.1.3.** User should be able to add multimedia items in comments.
   * **1.5.1.2.** Like 
      * **1.5.1.2.1.** User should be able to like posts.
      * **1.5.1.2.2.** User should be able to like comments.
      * **1.5.1.2.3.** User should be able to see the number of likes of a post or comment.
* **1.5.3.** Memory Item
   * **1.5.3.1.** Story
      * **1.5.3.1.1.** Registered user shall be able to add a story to the memory.
   * **1.5.3.2.** Title
      * **1.5.3.2.1.** Registered user shall be able to add a title to the memory.
   * **1.5.3.3.** Location
      * **1.5.3.3.1.** Registered  user shall be able to add a location to the memory.
   * **1.5.3.4.** Time
      * **1.5.3.4.1.** Registered user shall be able to add a mentioned time to the memory.
   * **1.5.3.5.** Multimedia
      * **1.5.3.5.1.** Registered user should be able to add multimedia to the memory as a memory item.
      * **1.5.3.5.2.** Multimedia contents should be viewed within the page or as a link
   * **1.5.3.6.** Tag
      * **1.5.3.6.1.** Registered user shall be able to add tags to the memory.

## Related issues
See all issues which belong to [Milestone 5](https://github.com/bounswe/bounswe2018group4/milestone/5).

## Tools & managing project
* Django for backend
* React for frontend
* Android Studio for Android Development
* Java for programming in Android.
* Python for development of frontend and backend.
* HTML & CSS for frontend
* Postman to test API.

## Team Evaluation Report
| Team member | Work done |
|---|---|
| Dilara Gökay | <ul><li>The procedure for improving the existing frontend for a better UI was quite beneficial since it enhanced my knowledge in React and Material UI. Besides, the new UI is more appealing to the users.</li><li>I have faced the trade-off between improving the UI and implementing functionalities due to limited time. I have learned that completing the deliverables is crucial.</li></ul> |
| Abdülkadir Aslan | |
| Yusuf Başpınar | |
| Alaattin Kaan Cerrah | |
| Büşra Hilal Cirit | |
| Yunus Emre Demirci | |
| Berke Esmer | <ul><li>I have learnt that uploading things into server is not easy as it looks.</li><li> I have seen seen that a project should leave a specific amount of time for unseen problems. This should be done outside of the planning. </li>|
| Emre Koç | <ul><li>I have learnt that if I am a project manager, I will separate my team into five parts (not just 3 parts as Android, Frontend and Backend) as Android, Frontend, Backend, Android-Backend and Frontend-Backend. Because Frontend and Android need to know how Backend works </li></ul>|
| Yunus Ege Saygılı | <ul><li>I have become a little more familiar with Django. </li></ul> |