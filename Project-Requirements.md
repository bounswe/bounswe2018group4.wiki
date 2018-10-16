# Glossary
> **Post**: The field that has a pinned map location and a story with detailed publish time, mentioned time and tag.  
> **Guest User**: A person who can only browse the site.  
> **Registered User**: A person who can post, comment, like and annotate on any written subject on the page.  
> **Admin**: A person who manages the site and has all the privileges.  
> **Profile Page**: The private page of the user.  
> **Profile Picture**: A picture belongs to the user.  
> **Header Picture**: A second picture which is covered back on the profile picture as in Facebook.  
> **Profile Description**: A text which tells about the user and edited by the user.  
> **Memory**: A post that consists of memory items.  
> **Memory Item**: A text or multimedia related to a person's history or recollection.   
> **Tag**: The information that gives a general idea about the post. Tags are used to make relations between posts.  
> **Story**: Every post has a story which tells us about the history related to the post.  
> **Description**: Information that gives general explanation about the post.  
> **Mentioned Time**: The time when the memory event took place or the time the memory is about.  
> **Recommendation**: Tags will be used for recommendations to be adjusted for the user.  
> **Pinned map**: The map in which has pins about the posts and users' story.  
> **Location**: Existence of the user whereby adding his/her geographical position.  
> **Multimedia**: Picture, video or audio.  
> **Annotate**: To footnote to any relevant information.  
> **Comment**: Users ideas about relevant posts.  
> **Homepage**: The root page in the application for users.  
> **Ban**: A permanent suspension of a registered user.  
> **System**: Operative background of the application which is hidden from the users.  
> **Google Maps API**: Data gives you accurate real-time information for mapping, navigation and places. about relevant posts.  
> **Database**: A database is an organized collection of data.  
> **Response Time**: System's answer time to a request.  
> **System Runtime**: The amount of time which a system is up online.  
> **Browser**: A computer program with a graphical user interface for displaying HTML files, used to navigate the World Wide Web.  
> **Follow** : An action to get news about another user. If a user follows another one, his/her memories will be showed on homepage.

# 1. Functional Requirements
## 1.1. Login & Registration
* **1.1.1.** Guest User shall be able to sign up.
* **1.1.2.** Guest User shall register with a unique handle.
* **1.1.3.** Registered User shall be able to login to their accounts.
## 1.2. Search
* **1.2.1.** Users shall be able to search memories.
   * **1.2.1.1.** Users shall be able to search by text.
   * **1.2.1.2.** Users shall be able to search by location.
   * **1.2.1.3.** Users shall be able to search by mentioned time.
   * **1.2.1.4.** Users shall be able to search by tag.
   * **1.2.1.5.** Users shall be able to search by posting time.
* **1.2.2.** Users shall be able to search users by username.
## 1.3. Follow
* **1.3.1.** Registered user should be able to follow another registered user’s account.
* **1.3.2.** User should be able to view the list of followers of any registered user.
* **1.3.3.** User should be able to view the list of followings of any registered user.
## 1.4. Recommendation
* **1.4.1.** Registered user shall be able to see user based recommendations.
* **1.4.2.** Registered user shall be able to see trending post based recommendations.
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
* **1.5.2.** Annotation
   * **1.5.2.1.** Annotations must be compliant with The W3C Web Annotation Model.
   * **1.5.2.2.** Any part of the images or the texts that a post contains shall be annotatable.
   * **1.5.2.3.** Any part of the texts that a comment contains shall be annotatable.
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

# 2.Non-Functional Requirements
* ## 2.1. Performance
  * **2.1.1.** The system shall work with the number of registered users without exceeding response time.
  * **2.1.2.** Response time for a request should be less than 2 seconds.
    * **2.1.2.1** The system also shall support search requests and handle them in less than 2 seconds.
* ## 2.2. Security
  * **2.2.1.** The application shall be secure against various attacks
     * **2.2.1.1.** Passwords of all users shall be stored encrypted
       * **2.2.1.1.1.** Passwords shall be at least 7 characters long.
       * **2.2.1.1.2.** Passwords shall contain both number and letter together.
* ## 2.3. Compatibility
  * **2.3.1.** The application shall be compatible with Android 4.4 _(Kitkat)_ or upper versions (94.3% of Android devices).
  * **2.3.2.** The system shall be compatible with different browsers.
    * **2.3.2.1.** It shall be compatible with Google Chrome v60.0.3112 or higher.
    * **2.3.2.2.** It shall be compatible with Mozilla Firefox v56.0 or higher.
    * **2.3.2.3.** It shall be compatible with Safari v11.0 or higher.
  * **2.3.3.** The system shall arrange the content size of the page as compatible for different screens.
* ## 2.4. Reliability
  * **2.4.1.** The system runtime should be greater than %98 of the time.
  * **2.4.2.** A database structure shall be formed and used in the application.
    * **2.4.2.1.** The system shall back up its database every week.
    * **2.4.2.2.** The system shall back up its database securely.
* ## 2.5. Annotations
  * **2.5.1.** The annotations shall be designed according to W3C format.
  * **2.5.2.** The annotations shall be stored in JSON format.
* ## 2.6. Accessibility
  * **2.6.1.** The system shall support "English" language.



