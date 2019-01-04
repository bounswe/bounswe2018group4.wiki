# Date: 30.11.2018

## Objectives (Executive Summary)

The aim of the milestone is to make sure that a registered user can create a post and a registered user can vote and/or comment a post.

## Deliverables and Their Status
| Task | Status |
|---|---|
| Create post | Partially Done*(1) |
| Add story to post | Done |
| Add title to post | Done |
| Add location to post | Partially Done*(2) |
| Add time to post | Partially Done*(3) |
| Add multimedia to post | Done |
| Add tag to post | Done |
| Vote | WIP |
| Comment | WIP |

* WIP: Work in Progress
* (1): In the android part, the application is not connected to the API regarding creating the post.
* (2): The location is only a value of string at the moment. It doesn't have any constraint or resolution.
* (3): The time is only a value of string at the moment. It doesn't have ant constraint or resolution.

## Evaluation of Status of Deliverables
Overall, we were not quite successful reaching in this milestone. Unfortunately, some of the tasks are partially completed and over due since we have not been able to predict the obstacles in front of us whilst developing.

* **Create post:** 
* **Add story to post:**
* **Add title to post:**
* **Add location to post:**
* **Add time to post:**
* **Add multimedia to post:**
* **Add tag to post:**
* **Vote:**
* **Comment:**

## Coding work done by each team member
| Team member | Work done |
|---|---|
| Dilara Gökay | <ul><li>Added story to post.</li><li>Added multimedia to post.</li></ul> |
| Abdülkadir Aslan |  |
| Yusuf Başpınar | <ul><li>Tested the API to see if it is working correctly.</li><li>Implemented the basic infrastructure of the post.</li></ul>|
| Alaattin Kaan Cerrah |  |
| Büşra Hilal Cirit | <ul><li>Added some alert errors on login and signup pages. </li></li><li>Added check mail and password functions.</li><li>Created a base page for post memory page.</li></ul> |
| Yunus Emre Demirci |  |
| Berke Esmer | <ul><li>Implemented the homepage of memories (feed)</li><li>Implemented the creating post page</li><li>Design of the both pages</li><li>Creating user stories & dummy data to test functionalities</li></ul> |
| Emre Koç | <ul><li>Completed the email verification</li><li>Tried to deploy Django API</li></ul> |
| Yunus Ege Saygılı |  <ul><li>Worked on memory(post) creation</li></ul> |

## Related requirements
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
See all issues which belong to [Milestone 4](https://github.com/bounswe/bounswe2018group4/issues?utf8=✓&q=is%3Aissue+milestone%3A%22Milestone+IV%22+).

## Tools & managing project
* Django for backend
* React for frontend
* Android Studio for Android Development
* Java for programming in Android.
* Python for development of frontend and backend.
* HTML & CSS for frontend
* Postman to test API.