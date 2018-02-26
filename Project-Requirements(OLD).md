## GLOSSARY

> **Post**: The field that has a pinned map location and a story with detailed publish time, mentioned time and tag.  
> **Tag**: The information that gives a general idea about the post. Tags are used to make relations between posts.  
> **Story**: Every post has a story which tells us about the history related to the post.  
> **Description**: Information that gives general explanation about the post.  
> **Recommendation**: Tags will be used for recommendations to be adjusted for the user.  
> **Pinned map**: The map in which has pins about the posts and users's story.  
> **User**: The person who can post, comment, like and annotate on any written subject on the page.  
> **Location**: Existence of the user whereby adding his/her geographical position.  
> **Multimedia**: Any type of recorded file especially in the format of mp3 or mp4.  
> **Annotate**: To footnote to any relevant information.  
> **Comment**: Users share their ideas about relevant posts.  
> **Profile Page**: The private page of the user.  
> **Google Maps API**: Data gives you accurate real-time information for mapping, navigation and places. about relevant posts.  
> **Database**: A database is an organized collection of data.
> **Guest**: A visitor to view the site.


## Requirements
### 1. Functional Requirements
     1.1. The User Requirements
          1.1.1. The user shall be able to add a new post  
               1.1.1.1. The user shall be able to add a description to the post
               1.1.1.2. The user shall be able to add a story to the post
               1.1.1.3. The user shall be able to see a publish time about the post
               1.1.1.4. The user shall be able to add a mentioned time to the post
               1.1.1.5. The user shall be able to add a location to the post
               1.1.1.6. The user shall be able to add a multimedia to the post
               1.1.1.7. The user shall be able to add a tag to the post
                    1.1.1.7.1 The user shall be able to see available tags
                    1.1.1.7.2 The user shall be able to add new tags
          1.1.2. The user shall be able to annotate
               1.1.2.1. The user shall be able to annotate a story
               1.1.2.2. The user shall be able to annotate a description
               1.1.2.3. The user shall be able to annotate a multimedia
          1.1.3. The user shall be able to view a post
               1.1.3.1. The user shall be able to see the comments on a post
               1.1.3.2. The user shall be able to like a post
          1.1.4. The user shall be able to see recommendations
          1.1.5. The user shall be able to view the homepage
               1.1.5.1. The user shall be able to view a pinned map
               1.1.5.2. The user should be able to view the trending posts
               1.1.5.3. The user should be able to view the recent posts.
          1.1.6. The user shall have profile page
               1.1.6.1. The user shall be able to see the posts he made in the profile page
               1.1.6.2. The user shall be able to see the most liked posts in the profile page
          1.1.7. The user shall be able to see other users' profile pages
          1.1.8. The user should be able to annotate a comment a post
               1.1.8.1. The user can add text to an annotation
               1.1.8.2. The user can add multimedia to an annotation
                    1.1.8.2.1. All multimedia items shall be supported
                    1.1.8.2.2. Multimedia contents shall be viewed within the page

     1.2. The System Requirements
          1.2.1. System shall use Google Maps API to view the pinned map.
          1.2.2. System shall have Database to keep all the data about posts.
          1.2.3. System shall be able to give recommendations about related content to the user.
              1.2.3.1. These recommendations should be based on the tags. 
              1.2.3.2. These recomandations should be based on the previous searches of the user.
          1.2.4. System shall have different types of users
              1.2.4.1. System shall have Admin to moderate the posts.
              1.2.4.2. System shall have Users to generate new posts.
              1.2.4.3. System shall have Guest to view existing content to visitor.
          1.2.5. System shall allow users to annotate images or texts which will be used for further enhancements to the system.
          1.2.6. System should decide on the sorting order of comments based on the likes.
          1.2.7. System shall require information about the posts.

### 2.Non-Functional Requirements
        2.1.1. The data of application shall be stored in JSON format
          2.1.2. The annotations shall be designed according to w3c format 
          2.1.3. A database structure shall be formed and used in the application
               2.1.3.1 The database shall be updated every week
          2.1.4. The system runtime shall be determined
               2.1.4.1. The system shall be online for a specific amount of time in day
          2.1.5. The application shall have compatibility with various systems
          2.1.6. The application shall be secure against various attacks
               2.1.6.1. Passwords of all users will be stored encrypted
          

