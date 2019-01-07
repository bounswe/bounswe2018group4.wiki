# Date: 02.01.2019

## Objectives (Executive Summary)

## Deliverable and Their Status
| Task | Status |
|---|---|
| Like & unlike a memory (Frontend & Android) | Done |
| Comment a memory (Frontend & Android) | Done |
| View comments of a memory (Frontend & Android) | Done |
| Search a user & memory (Frontend & Android) | Done |
| Add time resolution to memory (Frontend & Android) | Done |
| Add annotation (Frontend & Android) | Done |
| Display recommended posts (Frontend & Android) | Done |
| Choose location from pinned map (Frontend) | Done |
| Follow action (Frontend & Android) | Done |

## Evaluation of Status of Deliverables
Overall, this milestone was quite productive. We got more experienced in the platforms that we use and satisfied more requirements compared to the previous milestones.

* **Add annotation**:   
   * Frontend: Adding annotation could have been more user friendly (eg. by selecting text). In addition, it would be nice to view the annotations.
   * Android: Adding annotation is not very user friendly. But it is functional and this is what makes us happy.
* **Like & unlike a memory**:
   * Android: You can like and dislike after. The action works without any problem.
* **Comment a memory**: 
   * Android: You can comment on any post that you have the right to display. Comments are sorted as in descending order. Works good.
* **View comments of a memory**:
   * Android: You can also view a memory's comments without any problem. Works good.
* **Search a user & memory**:
   * Android: You can search a specific user with an input of any length or you can search a memory with again an input of any length. This is done.
* **Add time resolution to memory**:
   * Android: You can select options of 5 in total. Afterwards you can select whether there will be a time interval or a single time point. Finally, you can add a time. This is a perfect work done!
   * Frontend: You can select 5 time resolutions. These resolutions are not asked from the user explicitly but they are extracted according to the time fields (eg. decade, day, hour) user has filled. If a time interval is given, then resolution of the start and end time is shown the same.
* **Display recommended posts**:
   * Android & Frontend: This is mainly work of back-end. Through an API function, list is retrieved and displayed. Works good.
* **Follow action**:
   * Android: Follow action was missing for a long time in Android. It works now. Done.
* **Choose location from pinned map**:   
   * Frontend: This was quite challenging to implement, therefore, it is a significant achievement for us!

## Coding work done by each team member
| Team member | Work done |
|---|---|
| Dilara Gökay | <ul><li>Added like & dislike buttons to memories.</li><li>Implemented commenting a memory.</li><li>Implemented time resolution for a memory.</li><li>Added search functionality by username.</li><li>Connected all functionalities listed above to backend.</li><li>Connected pinned map to backend.</li><li>Displayed all comments made for memories.</li><li>Displayed recommended memories.</li><li>Implemented adding annotation to memories.</li></ul> |
| Abdülkadir Aslan | <ul><li>Implemented the edit profile page & functionality.</li></ul> |
| Yusuf Başpınar | <ul><li>Implemented location feature to be connected to map.</li><li>Implemented point location feature.</li></ul> | 
| Alaattin Kaan Cerrah | |
| Büşra Hilal Cirit | <ul> <li>Implemented edit profile page and connected to backend.</li> <li>Added map component to project and put it to create memory page.</li><li>Implemented follow user page and connected to backend.</li></ul> |
| Yunus Emre Demirci | <ul><li>Implemented the comment page & functionality.</li></ul> |
| Berke Esmer | <ul><li>Implemented the like and dislike functionalities.</li><li>Implemented the search actions. Search by username or search by memory is functional.</li><li>Implemented time resolution for a memory.</li><li>Added search functionality by username.</li><li>Implemented the annotation displaying.</li><li>Implemented the service to add an annotation.</li><li>Implemented the recommended memories section.</li></ul> |
| Emre Koç | <ul><li>Implement comment&vote functions added and developed</li><li>Implement advanced location field for memory</li><li>Implement advanced location for user profile </li><li>Implement redirect page after user confirm email address</li><li>Implement annotation create function according to TextPositionSelector type</li><li>Implement getting annotation creator</li><li>Implement getting annotation body</li><li>Implement getting annotation target</li><li>Implement getting an annotation by id</li><li>Deploy frontend on heroku</li></ul>|
| Yunus Ege Saygılı | <ul><li>Added advanced_location field to user and modified the related methods.</li><li>Designed and Implemented a more advanced location field for memories and modified related methods.</li><li>Added advanced_location field to user and modified the related methods.</li><li>Implemented Top Memories feature.</li><li>Implemented Memory Recommendations based on the tags of the user's memories.</li><li>Implemented Memory Search by tags.</li><li>Implemented User Search by username.</li><li>Implemented a more advanced time field for memories</li></ul>|

## Related requirements
User Stories:
<a href =https://github.com/bounswe/bounswe2018group4/wiki/User-Scenarios>here</a>

## Related issues
See all issues which belong to [Milestone 6](https://github.com/bounswe/bounswe2018group4/issues?q=is%3Aopen+is%3Aissue+milestone%3A%22Milestone+6+-+Final%22).

## Tools & managing project
* Django for backend
* React for frontend
* WebStorm for JavaScript
* Android Studio for Android Development
* Java for programming in Android.
* Python for development of frontend and backend.
* HTML & CSS for frontend
* Postman to test API.

## Team Evaluation Report
| Team member | Work done |
|---|---|
| Dilara Gökay | <ul><li>I discovered WebStorm and it enhanced my coding experience significantly. Syntax highlighting of the previous IDE that I used (Sublime Text) was quite poor.</li><li>I balanced my time for implementing a functionality and improving the UI better than I did until the previous milestone.</li><li>The time period for this milestone was the most efficient one among other milestones as I got more experienced in React and accelerated my work.</li></ul> |
| Abdülkadir Aslan | <ul><li> I have expanded my knowledge on IDEs and frameworks for Android programming.</li><li>I have learnt how should an efficient process of developing a software project must be. </li><li> I have broaden my perspective of using version controlling systems.</li></ul> |
| Yusuf Başpınar | <ul><li> I experienced Django for backend.</li><li> Now I know how to go through a software project effectively.</li><li> I know how to deal with sourcetree to keep track of branches and changes.</li></ul>|
| Alaattin Kaan Cerrah | |
| Büşra Hilal Cirit | <ul><li> I learnt about react components deeply.</li><li> I learnt how to connect Google API.</li><li> I learnt about issue management and describe problems.</li><li> I learnt how to manage my time on group projects.</li></ul>|
| Yunus Emre Demirci | <ul><li> I developed my knowledge on android programming. </li><li> I learned time management in major projects. </li><li> I learned how to manage issues. </li></ul> |
| Berke Esmer | <ul><li> I learned a lot on W3C annotation modeling. This was something told us for the entire year and I am glad that I finally stepped to learn it.</li><li>I learnt how to manage my time in case of a huge workload. Working between the finals is an experience actually. </li><li> I learnt on sending requests more.</li></ul> |
| Emre Koç |<ul><li>Learnt about W3C annotation model such as annotation type, target type, body type</li> <li>I have learnt sharing postman collection so that all group members show working urls and how the work</li><li>Using issues </li></ul> |
| Yunus Ege Saygılı | <ul><li>I have become more and more familiar and confident with Django and I was able to contribute a lot more than in the previous milestones.</li><li>I used PostMan a lot during this time. Although I used it before, now, I feel more comfortable using PostMan.</li><li>I used issues effectively. I used them to discuss the communication between frontend/android and backend and inform our firends about our functions. I tried to document our functions as clearly as possible so that our friends developing frontend/backend could easily use them and I liked doing it. Because documenting the functions helps the communication in a very efficient way.</li><li>I researched about W3C Web Annotation Data Model and helped designing the annotation model for our platform. For the first time ever, I know a thing or two about annotations. It is much simpler than I ever thought.</li></ul>|