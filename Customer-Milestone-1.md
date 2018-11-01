# Date: 30.10.2018

## Objectives (Executive Summary)

The aim of the milestone is to make sure that a user can register, a registered user can login, a registered user can create a post. These objectives also require well-defined requirements and a well-structured project plan. In addition, annotation-based user scenarios need to be written.

[Customer presentation](https://docs.google.com/presentation/d/16O_p8fs8ZK8i28Fn_mP0Z0tWY3NVjkz6oRbUV_jQ9gk/edit?usp=sharing) consists of screenshots and demo videos. Please download the videos if you'd like to watch them.

Please note that this milestone synthesises two team milestones: Milestone 3 and Milestone 4. However, Milestone 4 is on 11.06.2018 so Customer Milestone 1 does not consist of every deliverable in Milestone 4.

## Deliverables and Their Status
| Task | Status |
|---|---|
| Review of project requirements | Done |
| Project plan update (based on customer feedback) | Done |
| Annotation based user scenarios | Done |
| Basic Homepage | Done |
| Login Form | Done |
| Sign Up Form | Done |
| Compatibility of above three in Android, Frontend and Backend parts. | Done |
| Create post | Partially Done |
| Add story to post | Done |
| Add title to post | Done |
| Add location to post | Partially Done |
| Add time to post | Partially Done |
| Add multimedia to post | Done |
| Add tag to post | Done |
| Vote | Partially Done |
| Comment | Partially Done |

## Evaluation of Status of Deliverables
* **Review of project requirements** : Our customers have asked us to review and improve the project requirements we have come up so far. They were not really good structured and there were some unnecessary parts. We have came up with the final version of it.
* **Project plan update** : We created our new project plan for the development process stage by stage.
* **Annotation based user scenarios** : We had been assigned with this homework. It was to create user stories giving examples of usage of annotations.
* **Basic Homepage** : For all three platforms, we created a basic homepage to welcome the user. This page consists of feed, log out option and creating a new post. We used Material UI to improve user interface of this page.
* **Login Form** : For all three platforms, we have a login form/activity for user to enter to the system. User receives a user friendly warning if his/her e-mail and password do not match. We used Material UI to improve user interface of this page.
* **Register Form** : For all three platforms, we have a register form/activity for user to register to the system. User receives a user friendly warning if s/he enters an invalid e-mail (eg. without @) or a password shorter than 7 characters or a password which does not consists of both letters and numbers or taken e-mail or taken username. User receives e-mail after registration in order to verify his/herself. We used Material UI to improve user interface of this page.
* **Create post:** 
* **Add story to post:** 
* **Add title to post:** For both Android and web, user can give a title to his/her memory.
* **Add location to post:**  For both Android and web, user can give a location to his/her memory. Input is taken as string. It doesn't have any constraint or resolution.
* **Add time to post:** For both Android and web, user can add an exact time (date&hour) or decade. In the future, user should be able see more time selection options.
* **Add multimedia to post:** For both Android and web, user can add multimedia. It should be inline in web part in the future.
* **Add tag to post:** For both Android and web, user can add one or more tags to the memory.
* **Vote:** For both Android and web, user can vote but this part is not connected to backend.
* **Comment:** For Android, user can comment but this part is not connected to backend.
* **Compatibility of above three in Android, Frontend and Backend parts** : The backend API is connected to both Android an Frontend platforms except creating post.

## Coding work done by each team member
| Team member | Work done |
|---|---|
| Dilara Gökay |  <ul><li>Restructured repository since it used to be disorganised.</li><li>Improved frontend so that Material UI was adapted in login, signup and home page.</li><li>Added static feeds to home page.</li><li>Developed page for creating post.</li><li>Updated project plan using Project Libre</li><li>Initiated a simple login & signup page for frontend side of the project (without backend compatibility)</li></ul>  |
| Abdülkadir Aslan |  |
| Yusuf Başpınar | <ul><li>Worked with backend team to create Sign Up and Login APIs.</li><li>Changing few fields in the requirements.</li></ul> |
| Alaattin Kaan Cerrah | <ul><li>Worked in forntend team to create Sign Up and Login pages.</li><li>Changed some requirement fields that has to be changed.</li></ul> |
| Büşra Hilal Cirit | <ul><li>Updated project requirements according to feedback of the customer</li><li>Worked on frontend login & signup functions and made it compatible with backend.</li><li>Added some alert errors on login and signup pages. </li></li><li>Added check mail and password functions.</li><li>Created a base page for post memory page.</li></ul>|
| Yunus Emre Demirci | <ul><li>Worked with Android team to create Login and Register Fragments.</li><li>Changing some requirement fields.</li><li>Worked with Android team to create homepage of memories.</li></ul> |
| Berke Esmer | <ul><li>Created the base classes of Android application</li><li>Implemented Login and Register Fragments</li><li>The application is connected to the API.</li><li>Implemented the homepage of memories (feed)</li><li>Implemented the creating post page</li><li>Design of the both pages</li><li>Creating user stories & dummy data to test functionalities</li></ul> |
| Emre Koç | <ul><li>Setup the basis of django project</li><li>Create an app named login in our django project</li><li>Download the requirement libraries</li></ul> |
| Yunus Ege Saygılı | <ul><li>Implemented the Sign Up and Login APIs with backend team.</li><li>Created the necessary table(s) in the database.</li></ul> |

## Related requirements
### 1.1. Login & Registration
* **1.1.1.** Guest User shall be able to sign up.
* **1.1.2.** Guest User shall register with a unique handle.
* **1.1.3.** Registered User shall be able to login to their accounts.
### 2.3. Compatibility
  * **2.3.1.** The application shall be compatible with Android 4.4 _(Kitkat)_ or upper versions (94.3% of Android devices).
  * **2.3.2.** The system shall be compatible with different browsers.
    * **2.3.2.1.** It shall be compatible with Google Chrome v60.0.3112 or higher.
    * **2.3.2.2.** It shall be compatible with Mozilla Firefox v56.0 or higher.
    * **2.3.2.3.** It shall be compatible with Safari v11.0 or higher.
### 1.5. Post (Memory)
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

## Project plan
See [project plan for CMPE451](https://github.com/bounswe/bounswe2018group4/blob/master/resources/Project%20Plan/Project%20Plan%20451.pdf).

## Related issues
See all issues which belong to [Milestone 3](https://github.com/bounswe/bounswe2018group4/issues?utf8=%E2%9C%93&q=is%3Aissue+milestone%3A%22Milestone+III%22+) and [Milestone 4](https://github.com/bounswe/bounswe2018group4/issues?utf8=✓&q=is%3Aissue+milestone%3A%22Milestone+IV%22+).

## Tools & managing project
* Project Libre for creating the project plan
* Django for backend
* React for frontend
* Android Studio for Android Development
* Java for programming in Android.
* Python for development of frontend and backend.
* HTML & CSS for frontend
* Postman to test API.
* Google Docs for handling some non-code and shared assignments (eg. project requirements)