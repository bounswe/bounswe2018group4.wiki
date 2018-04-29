# Test Case 1
**Name:** Adding Annotation

**Reference to Requirement:** 1.1.2.5.3.

**Designed by:** [Alaattin Kaan Cerrah](https://github.com/bounswe/bounswe2018group4/wiki/Alaattin-Kaan-Cerrah)

**Design Date:** 29.03.2018

**Preconditions:**
* User must be signed in.
* User must be viewing a memory.

|   Test Name    |     Test Scenario     |    Test Steps    |    Test Input  | Expected Output|
| ------------- | ------------- | ------------- | ------------- |  -------------  |
|  Adding Annotation | Add and annotation about a memory  | User clicks on the annotation button. | Click on the annotation button |  User's name shall appear in memory's annotation's list.  |

 # Test Case 2
**Name:** Search Action

**Reference to Requirement:** 1.1.1.2. , 1.1.2.4. , 2.1.2.1 

**Designed by:** [Yusuf Başpınar](https://github.com/bounswe/bounswe2018group4/wiki/Yusuf-Başpınar)

**Preconditions:**
* If user wants to get personal recommendations while searching the user should be signed in.
* Otherwise guest can make searches.

|   Test Name    |     Test Scenario     |    Test Steps    |    Test Input  | Expected Output|
| ------------- | ------------- | ------------- | ------------- |  -------------  |
| Search Action | Searching related post, location or mentioned time via search bar.| Users enters a text on the search bar. User clicks the "Search" button or "Enter" key.  | Click on the search button and writing text in it. |  User is directed into search page, which contains related topic.| 

 # Test Case 3
**Name:** Follow a User

**Reference to Requirement:** 1.1.2.3.1

**Designed by:** [Büşra Hilal Cirit](https://github.com/bounswe/bounswe2018group4/wiki/Busra-Hilal-Cirit)

**Design Date:** 30.03.2018

**Preconditions:**
* User must be signed in.

|   Test Name    |     Test Scenario     |    Test Steps    |    Test Input  | Expected Output|
| ------------- | ------------- | ------------- | ------------- |  -------------  |
| Follow a User | Following a user by search | Search and go to user's profile page. Click on follow button. | A click on follow button. |  The user shall be added to the followed user's follower list and vice versa.| 

# Test Case 4
**Name:** Profile Photo Upload

**Reference to Requirement:** 1.1.2.2.1.

**Designed by:** [Berke Esmer](https://github.com/bounswe/bounswe2018group4/wiki/Berke-Esmer)

**Design Date:** 31.03.2018

**Preconditions:**
* User must be signed in.
* User must be in his profile page.

|   Test Name    |     Test Scenario     |    Test Steps    |    Test Input  | Expected Output|
| ------------- | ------------- | ------------- | ------------- |  -------------  |
|  Profile Photo Upload | Adding a profile picture or changing the existing one to another | First, open profile page then click on the profile customization button and finally click on the profile picture, choose the new picture | A 'jpg, png' file containing the picture to upload. (Maximum 5MB) | A new profile page with the new picture |

# Test Case 5
**Name:** Changing E-Mail Address and Password

**Reference to Requirement:** 1.1.2.8.1 and 1.1.2.8.2

**Designed by:** [Yunus Ege Saygılı](https://github.com/bounswe/bounswe2018group4/wiki/Yunus-Ege-Sayg%C4%B1l%C4%B1)

**Preconditions:**
* User must be signed in.
* User must be in the account settings page.

|   Test Name    |     Test Scenario     |    Test Steps    |    Test Input  | Expected Output|
| ------------- | ------------- | ------------- | ------------- |  -------------  |
|  Changing E-mail Address (Success) | User wants to change his/her e-mail to a new valid e-mail address.  | User enters his/her new e-mail address and existing password and clicks "Save Settings".| New e-mail address, existing password and click on "Save Settings" button. |  User's e-mail address is changed.  |
|  Changing E-mail Address (Fail) | User wants to change his/her e-mail to an e-mail address that is already used.  | User enters his/her new e-mail address and existing password and clicks "Save Settings".| The invalid e-mail address, existing password and click on "Save Settings" button. |  User's e-mail address is not changed. A warning is given to the user indicating that the e-mail address is already in use by a registered user.  |
|  Changing E-mail Address (Fail) | User wants to change his/her e-mail to a new valid e-mail address.  | User enters his/her new e-mail address but enters his/her existing password incorrectly and clicks "Save Settings".| New e-mail address, existing password(incorrect) and click on "Save Settings" button. |  User's e-mail address is not changed. A warning is given to the user indicating that the user entered his/her existing password incorrectly.  |
|  Changing Password (Success) | User wants to change his/her password to a new valid password.  | User enters the new password he/she wants and his/her existing password. Then he/she clicks "Save Settings". | New password, existing(soon to be old) password and click on "Save Settings" button.  |  User's password is changed.  |
|  Changing Password (Fail) | User wants to change his/her password to an invalid password.  | User enters the new password he/she wants and his/her existing password but that new password does not obey the password policy. Then he/she clicks "Save Settings". | The invalid password, existing password and click on "Save Settings" button.  |  User's password is not changed. A warning is given to the user indicating that the new password does not obey the password policy.  |
|  Changing Password (Fail) | User wants to change his/her password to a new valid password.  | User enters the new password he/she wants but enters his/her existing password incorrectly. Then he/she clicks "Save Settings". | New password, existing password(incorrect) and click on "Save Settings" button.  |  User's password is not changed. A warning is given to the user indicating that the user entered his/her existing password incorrectly.  |

# Test Case 6
**Name:** Admin Bans a User

**Reference to Requirement:** 1.1.3.2

**Designed by:** [Dilara Gökay](https://github.com/bounswe/bounswe2018group4/wiki/Dilara-G%C3%B6kay)

**Design Date:** 01.04.2018

**Preconditions:**
* Admin must be signed in.

|   Test Name    |     Test Scenario     |    Test Steps    |    Test Input  | Expected Output|
| ------------- | ------------- | ------------- | ------------- |  -------------  |
|  Ban User | Admin wants to ban a user since user insulted another user | First, open profile page of the user, then click on the "Delete profile" button on the profile. | Click "Delete profile" button | A pop-up screen must appear |
| Accept Ban User | Admin wants to ban a user since user insulted another user | First, open profile page of the user, then click on the "Delete profile" button on the profile. Click yes on the pop-up | Click "yes" button | User must be banned. |
| Deny Ban User | Admin wants to ban a user but then she/he changes her/his mind. | First, open profile page of the user, then click on the "Delete profile" button on the profile. Click no on the pop-up | Click "no" button | User should not be banned. ie. Nothing should happen in the system | 

# Test Case 7
**Name:** View Memory 

**Reference to Requirement:** 1.1.1.3 and 1.1.2.5.1

**Designed by:** [Emre Koç](https://github.com/bounswe/bounswe2018group4/wiki/Emre-KO%C3%87)

**Design Date:** 01.04.2018

**Preconditions:**
* User can be either registered or unregistered.

|   Test Name    |     Test Scenario     |    Test Steps    |    Test Input  | Expected Output|
| ------------- | ------------- | ------------- | ------------- |  -------------  |
|  View Memory | User wants to see the added memories | User clicks "Home Page" button and views memories | Click "Home Page" button | Home Page including memories |

# Test Case 8
**Name:** View The Owner of A Post

**Reference to Requirement:** 1.1.1.1 and 1.1.2.3

**Designed by:** [Kadir Aslan](https://github.com/bounswe/bounswe2018group4/wiki/Kadir-Aslan)

**Design Date:** 01.04.2018

**Preconditions:**
* Registered and Guest users shall be able to see the owner of a post.

|   Test Name    |     Test Scenario     |    Test Steps    |    Test Input  | Expected Output|
| ------------- | ------------- | ------------- | ------------- |  -------------  |
|  View Owner (Guest) | Guest User wants to see the owner of a post | User clicks "Name of the Owner" and views related profile | Click "Name of the Owner" | Profile Page of the Owner|
|  View Owner (Registered) | Registered User wants to see the owner of a post | User clicks "Name of the Owner" and views related profile | Click "Name of the Owner" | Profile Page of the Owner|

# Test Case 9
**Name:** Post A Memory

**Reference to Requirement:** 1.1.2.5.2

**Designed by:** [Yunus Emre Demirci](https://github.com/bounswe/bounswe2018group4/wiki/Yunus-Emre-Demirci)

**Preconditions:**
* User must be signed in.

|   Test Name    |     Test Scenario     |    Test Steps    |    Test Input  | Expected Output|
| ------------- | ------------- | ------------- | ------------- |  -------------  |
|  Post Memory | Registered user wants to post memory| User enters his/her memory location, mentioned time, story, multimedia and clicks "Save Memory". | New memory and click on "Save Memory" button. | Home Page including memories|